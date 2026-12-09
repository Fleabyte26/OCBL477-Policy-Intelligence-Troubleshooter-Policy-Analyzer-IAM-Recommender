# OCBL477 - Policy Intelligence: Troubleshooter, Policy Analyzer, IAM Recommender

You investigate one service account (analyzer-sa) that cannot read a bucket: first prove the access problem, then find who holds roles/editor, then ask IAM Recommender for a smaller role. Read the "what you should see" line under each block, that is the learning part.

## Known lab traps/bugs (read first)

1. Same checker family as OCBL475: it can look for the lab's command text, not only the results. The blocks below are the lab's commands. Paste them exactly, do not edit them, and keep everything in one terminal session.
2. On the lab page, several commands have your real project ID typed into them. Here the PROJECT_ID variable is used in those places instead, so one file works for everyone. If a Check my progress scores 0 after two tries, use "Plan B" at the bottom: it prints the lab's commands with your real project ID filled in.
3. If the terminal reconnects, the variables are gone. Paste Block 1A again before continuing.
4. The lab text for Task 2 names the command "gcloud policy-intelligence troubleshoot-policy iam". The command that works is gcloud policy-troubleshoot iam (the one in the block).
5. In Task 2, UNKNOWN_INFO_DENIED with an ERROR_IAM_DENY error is the expected result, not a failure. In Task 4, an empty list [] is the expected result.
6. APIs need a moment after being enabled. If Block 2A or 3B errors with "API not enabled" or "permission denied", wait 30 seconds and paste it again.
7. The checker lags. Wait 30-60 seconds and click again.
8. Check the lab countdown, do not trust the advertised duration.

## Task 1. Configure the environment

Block 1A - variables (nothing to edit):

```bash
export PROJECT_ID=$(gcloud config get-value project)
export SERVICE_ACCOUNT="analyzer-sa@${PROJECT_ID}.iam.gserviceaccount.com"
export BUCKET_NAME="${PROJECT_ID}-data"

echo "PROJECT_ID is set to: $PROJECT_ID"
echo "SERVICE_ACCOUNT is set to: $SERVICE_ACCOUNT"
echo "BUCKET_NAME is set to: $BUCKET_NAME"
```

You should see three lines, each with your project ID (qwiklabs-gcp-...) inside. None may be blank.

Block 1B - enable the APIs:

```bash
gcloud services enable policytroubleshooter.googleapis.com cloudasset.googleapis.com recommender.googleapis.com policysimulator.googleapis.com
gcloud services list --enabled --format='value(config.name)' | grep -c -E 'policytroubleshooter|cloudasset|recommender|policysimulator'
```

You should see "Operation ... finished successfully" and then the number 4.

Check my progress: Set environment variables, and enable APIs.

## Task 2. Troubleshoot access with Policy Troubleshooter

Block 2A - ask whether analyzer-sa can read objects in the bucket (long JSON answer):

```bash
gcloud policy-troubleshoot iam "//storage.googleapis.com/projects/_/buckets/${BUCKET_NAME}" --permission=storage.objects.get --principal-email=${SERVICE_ACCOUNT} --format=json | jq .
```

You should see a long JSON document with "access" and "explainedPolicies".

Block 2B - the same question, filtered to what matters:

```bash
gcloud policy-troubleshoot iam "//storage.googleapis.com/projects/_/buckets/${BUCKET_NAME}" --permission=storage.objects.get --principal-email="${SERVICE_ACCOUNT}" --format=json | jq --arg sa "${SERVICE_ACCOUNT}" '{ overall_access: .access, errors: .errors, service_account_bindings: [ .explainedPolicies[] | (.bindingExplanations // [])[] | select(.memberships | keys | any(. == "serviceAccount:" + $sa)) ] }'
```

You should see three things:
- "overall_access": "UNKNOWN_INFO_DENIED" - the tool cannot give a final yes/no, because your account cannot see organization-level deny policies.
- an error with "reason": "ERROR_IAM_DENY" - that is the same missing visibility, not a broken command.
- "service_account_bindings": [] - the important one. The service account is in no allow binding that grants storage.objects.get. That confirms the reported access problem.

Check my progress: Troubleshoot access with Policy Troubleshooter

## Task 3. Audit permissions with Policy Analyzer

Block 3A - give analyzer-sa the Editor role (the lab does this on purpose, to have something to find):

```bash
gcloud projects add-iam-policy-binding $PROJECT_ID --member="serviceAccount:${SERVICE_ACCOUNT}" --role="roles/editor" --condition=None --format=json | jq .
```

You should see the project policy, with analyzer-sa listed under roles/editor.

Block 3B - find everyone who holds roles/editor on the project:

```bash
gcloud asset analyze-iam-policy --project=$PROJECT_ID --roles="roles/editor" --format=json | jq .
```

You should see analysisResults listing every principal with roles/editor, including serviceAccount:analyzer-sa@... This is how you find all over-privileged principals in one query instead of reading the whole policy.

Check my progress: Audit permissions with Policy Analyzer

## Task 4. Identify potential optimizations with IAM Recommender

```bash
gcloud recommender recommendations list --project=$PROJECT_ID --location=global --recommender=google.iam.policy.Recommender --format=json | jq .
```

You should see []. Recommender needs up to 90 days of usage data, so a new lab project has nothing to suggest. In a real project it would propose replacing roles/editor with something smaller, such as roles/storage.objectViewer.

Check my progress: List IAM Recommendations

## Plan B (only if a check scores 0 after two tries)

This prints the lab's commands with your real project ID typed in, exactly as the lab page shows them.

```bash
cat > ~/planb.txt <<'EOF'
# TASK 1
export SERVICE_ACCOUNT="analyzer-sa@PROJECT_X.iam.gserviceaccount.com"
export BUCKET_NAME="PROJECT_X-data"
# TASK 3
gcloud projects add-iam-policy-binding PROJECT_X --member="serviceAccount:${SERVICE_ACCOUNT}" --role="roles/editor" --condition=None --format=json | jq .
gcloud asset analyze-iam-policy --project=PROJECT_X --roles="roles/editor" --format=json | jq .
# TASK 4
gcloud recommender recommendations list --project=PROJECT_X --location=global --recommender=google.iam.policy.Recommender --format=json | jq .
EOF
sed -i "s|PROJECT_X|`gcloud config get-value project`|g" ~/planb.txt
cat ~/planb.txt
```

You should see the commands with your project ID in them. Select the lines under the task that failed, copy them from the terminal, paste them, press Enter, wait 30 seconds and click Check my progress again. Task 2 has no project ID in it, so it has no Plan B: paste Blocks 2A and 2B again.

## Quiz

This lab has no quiz questions.
