# AI_projects
Ec2_metrics_prediction using sagemaker AI.

Detailed explanation of pipeline code:

1. Imports and Setup
Imports standard Python libraries, AWS SDKs (boto3, sagemaker), pandas, scikit-learn, and logging.
Loads environment variables from .env for AWS region, S3 bucket, and SageMaker role.
Ensures the local data directory exists.
2. Collect EC2 Metrics
Connects to AWS EC2 and CloudWatch using OIDC (no explicit credentials).
Fetches EC2 instances filtered by a specific tag.
For each instance, collects metrics for the last 30 days:
CPUUtilization (default CloudWatch metric, percent)
Memory Utilization (requires CloudWatch Agent, percent)
DiskReadBytes (default CloudWatch, bytes)
NetworkIn (default CloudWatch, bytes)
DiskUsedPercent (requires CloudWatch Agent, percent)
Merges metrics by timestamp, rounds to the nearest hour, and builds a list of metric records.
3. Data Preparation
Converts the metrics list to a pandas DataFrame.
Defines mandatory metrics: CPU_Utilization_Percent, Network_In_Bytes.
Defines optional metrics: Network_Out_Bytes, Disk_Read_Bytes, Memory_Utilization_Percent, Disk_Used_Percent, Disk_Write_Bytes, Disk_Read_Ops, Disk_Write_Ops.
Fills missing values for all metrics with 0.
Excludes rows missing any mandatory metric (robust to missing columns).
Selects all available metrics for model features.
4. Feature Scaling
Scales features using StandardScaler for model training and prediction.
5. Save Metrics and Upload to S3
Saves the metrics DataFrame to CSV.
Uploads the CSV to the specified S3 bucket.
6. Model Training (SageMaker)
Sets up SageMaker session and selects the cheapest available instance type for training.
Trains an XGBoost regression model using the metrics CSV from S3.
Handles resource cleanup: deletes previous endpoint, endpoint config, and model if they exist.
7. Model Deployment
Deploys the trained model to a SageMaker endpoint.
8. Prediction
For each row in the scaled feature DataFrame:
Sends the feature vector to the SageMaker endpoint.
Decodes the response and converts it to percent if needed.
Stores the prediction in the DataFrame.
9. Recommendation Logic
Based on predicted usage and optional metrics, recommends:
Upgrade Needed: if usage or memory/disk is above the upgrade threshold.
Consider Downgrade: if usage or memory/disk is below the downgrade threshold.
OK: otherwise.
Recommends instance type (m5.large, t3.medium, or Current) based on recommendation.
10. Triggered Metrics and Cost Estimation
Flags which metrics triggered recommendations.
Adds instance family.
Estimates hourly cost using AWS Pricing API (with fallback static prices).
11. Save Predictions and Cleanup
Saves predictions and recommendations to CSV.
Cleans up SageMaker resources (endpoint, config, model) after predictions.
12. Debug Logging
Logs feature columns, variance, min/max/sample values, and prediction payloads/responses for debugging.
Summary:
This pipeline automates EC2 metrics collection, model training, deployment, prediction, and recommendations using AWS and Python. It is robust to missing metrics, uses best practices for resource cleanup, and provides detailed logging for debugging and traceability.
