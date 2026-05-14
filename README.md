# AWS Bedrock RAG — Financial 10-K Q&A

A production-shape RAG deployment on AWS that answers natural-language questions about SEC 10-K filings. End-to-end pipeline: S3 storage → Bedrock Knowledge Base (with Titan embeddings + OpenSearch Serverless) → Lambda (RetrieveAndGenerate) → API Gateway → HTML frontend.

## Business problem

Equity research analysts spend hours searching SEC filings, earnings transcripts, and analyst notes for specific information. Questions like "What does Tesla say about Robotaxi regulations?" require precise, cited answers from actual source documents. A general-purpose LLM cannot answer these because it never saw the firm's specific filings. The local RAG prototype (see [finrag-pipeline](https://github.com/vamkotss/financial-rag-sec-filings)) runs on a laptop with self-hosted FAISS, which is not deployable for financial services clients who need managed compliance, audit logging, network isolation, identity controls, and encryption everywhere. This project takes the same RAG capability and deploys it on AWS with enterprise-shape infrastructure.

## Architecture
USER QUERY
                                          |
                                          v
                                   +---------------+
                                   |  API Gateway  |
                                   |  (HTTP API)   |
                                   |  CORS enabled |
                                   +-------+-------+
                                           |
                                           v
                                   +-------+-------+
                                   |    Lambda     |
                                   |  Python 3.13  |
                                   |  (boto3)      |
                                   +-------+-------+
                                           |
                                           | RetrieveAndGenerate
                                           v
                            +--------------+--------------+
                            |  Bedrock Knowledge Base     |
                            |  - Titan Text Embeddings V2 |
                            |  - Claude Haiku 4.5         |
                            +--------------+--------------+
                                           |
                          +----------------+----------------+
                          |                                 |
                          v                                 v
            +-------------+-------------+      +------------+-----------+
            |       Amazon S3           |      |  OpenSearch Serverless |
            |  SEC 10-K HTML filings    |      |  Vector store          |
            |  - AAPL, META, NVDA, TSLA |      |  (managed by KB)       |
            |  KMS encrypted at rest    |      +------------------------+
            +---------------------------+
## Corpus

Four real SEC 10-K filings, downloaded from sec.gov:

- Apple Inc (AAPL) — FY2024
- Meta Platforms (META) — FY2025
- Nvidia Corporation (NVDA) — FY2025
- Tesla Inc (TSLA) — FY2025

## Key design decisions

**Bedrock over self-hosted LLM**: managed compliance, model variety in one API, BAA-eligible for regulated workloads. Self-hosting an open-source LLM means managing GPU instances, model weights, autoscaling, patching — operational burden not worth it for financial services clients.

**Bedrock Knowledge Bases over a DIY RAG pipeline**: eliminates the entire chunking and embedding infrastructure. Bedrock handles document parsing, chunking strategy, embedding generation, and vector storage as a managed service. This dramatically reduces operational and compliance surface area compared to my [self-hosted FAISS prototype](https://github.com/vamkotss/financial-rag-sec-filings).

**OpenSearch Serverless over Pinecone**: native AWS integration with Bedrock Knowledge Bases, stays inside the same compliance boundary, no additional vendor BAA negotiation. For financial services clients, vendor count matters for procurement.

**Lambda over EC2/ECS**: access pattern is request-response and bursty. Lambda's pay-per-invocation pricing fits the pattern. Cold starts are mitigated for production with provisioned concurrency.

**HTTP API over REST API in API Gateway**: cheaper, auto-deploys configuration changes, simpler routing. Sufficient for single-purpose Lambda integration.

**Claude Haiku 4.5 over Sonnet**: ~10x cheaper, fast enough for grounded Q&A where the model is synthesizing provided context rather than reasoning creatively.

**Inference profile ARN over direct foundation model ARN**: newer Anthropic models require inference profile invocation for on-demand throughput. This is an AWS deployment detail you only learn by hitting the error.

**CORS preflight handled in Lambda**: HTTP API CORS configuration handles most cases, but explicitly returning CORS headers in Lambda for OPTIONS requests guarantees browser compatibility even for edge cases.

**Separate IAM execution role with least privilege**: Lambda has its own role with only `AWSLambdaBasicExecutionRole` (CloudWatch logs) and `AmazonBedrockFullAccess`. Production would scope Bedrock permissions to specific actions (`bedrock:RetrieveAndGenerate`) on specific Knowledge Base ARNs.

## What I would improve for production

- **VPC endpoints** for Bedrock and S3 to keep all traffic on the AWS private network
- **CloudWatch alarms** on Lambda errors and p95 latency
- **API Gateway throttling and API keys** for rate limiting and access control
- **Bedrock Guardrails** to filter PII in inputs and outputs
- **CloudTrail logging** for HIPAA/SOC2 audit trail
- **X-Ray tracing** for distributed request flow visibility
- **Parameterize KB ID and model ARN** via Lambda environment variables instead of hardcoded
- **Query decomposition** for multi-entity questions (single-vector retrieval struggles with "compare A and B" patterns)
- **Reranking** with Cohere Rerank or cross-encoder for retrieval precision
- **Provisioned concurrency** on Lambda to eliminate cold starts on the query path

## Stack

- **Compute**: AWS Lambda (Python 3.13, boto3)
- **API**: Amazon API Gateway (HTTP API) with CORS
- **LLM platform**: Amazon Bedrock
- **Foundation model**: Claude Haiku 4.5 (via inference profile)
- **Embeddings**: Amazon Titan Text Embeddings V2
- **Vector store**: Amazon OpenSearch Serverless (managed by Bedrock KB)
- **Document storage**: Amazon S3 with KMS encryption
- **Frontend**: Static HTML + vanilla JavaScript
- **IAM**: Least-privilege execution role

## Cost model

Approximate costs for the build and testing:

- **OpenSearch Serverless**: ~$0.50-1.00 per hour (largest cost)
- **Bedrock per query**: ~$0.001-0.003 (Titan embeddings + Claude generation)
- **Lambda invocations**: sub-cent per request
- **API Gateway**: $1.00 per million requests
- **S3 storage**: pennies per month for 8MB of filings

For a moderate-volume internal tool (10,000 queries/month), total cost is under $1,500/month, primarily driven by OpenSearch Serverless baseline. Cheaper than self-hosting equivalent GPU infrastructure.

## Files

- `lambda/lambda_function.py` — Lambda handler that wraps Bedrock RetrieveAndGenerate
- `frontend/index.html` — Static HTML frontend that calls the API
- `screenshots/` — Demo screenshots showing working end-to-end flow

## Setup notes

To replicate this deployment:

1. Create an S3 bucket in us-east-1, upload SEC 10-K filings
2. Create a Bedrock Knowledge Base pointing at the S3 bucket, use Titan Text Embeddings V2, quick-create OpenSearch Serverless
3. Sync the data source and wait for ingestion (~15-30 min)
4. Create an IAM role for Lambda with `AWSLambdaBasicExecutionRole` + `AmazonBedrockFullAccess`
5. Create a Lambda function with the code in `lambda/lambda_function.py`, set timeout to 30 seconds, use the role from step 4
6. Update `KNOWLEDGE_BASE_ID` and `MODEL_ARN` in the Lambda code with your values
7. Add an API Gateway trigger (HTTP API, Open auth) to the Lambda
8. Configure CORS on the API Gateway: Origin `*`, Headers `Content-Type`, Methods `POST, OPTIONS`
9. Update the API URL in `frontend/index.html`
10. Serve the frontend locally: `python -m http.server 8000` then open `http://localhost:8000/index.html`

## Related projects

- [finsentiment-pipeline](https://github.com/vamkotss/finsentiment-pipeline) — LLM pipeline for financial news sentiment classification
- [financial-rag-sec-filings](https://github.com/vamkotss/financial-rag-sec-filings) — Self-hosted RAG prototype this AWS version was built from

## License

MIT