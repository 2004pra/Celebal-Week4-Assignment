# Building an End-to-End Data Pipeline on Azure — From Zero to Pipeline

This project is about understanding how Azure's data services actually talk to each other. I built a complete data pipeline using **Azure Storage Account** and **Azure Data Factory V2** that reads a CSV file from one blob container, validates its metadata, and copies it to a destination container — all automated, all in the cloud.

No third-party tools. No code. Just Azure services wired together properly.

---

## What I Built

```
Blob Container (source)
        │
        │  ← Linked Service (ADF reads from here)
        ▼
Azure Data Factory V2
   ├── Get Metadata  →  validates file exists, name, size
   └── Copy Data     →  moves data to destination
        │
        ▼
Blob Container (destination)
        └── output.csv  ← created automatically by ADF
```

The pipeline doesn't just blindly copy — it first checks the file exists and grabs its metadata, then proceeds to copy. That's a pattern you'll use in real production pipelines too.

---

## Services Used

- **Azure Resource Group** — logical container for all resources
- **Azure Storage Account** — holds source and destination blob containers
- **Azure Data Factory V2** — orchestrates the pipeline (NOT V1, that's deprecated)
- **IAM Roles** — gives ADF permission to read/write to Storage

---

## Prerequisites

- An active Azure account (free tier works fine)
- A sample CSV file — I used the [Superstore dataset from Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- Basic familiarity with the Azure Portal

---

## Step 1 — Create a Resource Group

A Resource Group is just a folder for your Azure resources. Everything in this project lives inside it.

1. Go to [portal.azure.com](https://portal.azure.com)
2. Search **Resource Groups** → click **Create**
3. Fill in:
   - **Subscription** → your subscription
   - **Name** → something like `rg-adf-pipeline`
   - **Region** → pick one close to you (I used East US)
4. Click **Review + Create** → **Create**

> Keep note of which region you pick. Every other service needs to be in the **same region** to avoid latency and egress costs.

---

## Step 2 — Set Up Storage Account and Upload CSV

If you already have a Storage Account, you can use it — just make sure it's in the same region as your Resource Group.

### Create two containers

Go to your Storage Account → **Containers** → **+ Container**

| Container Name | Purpose |
|---|---|
| `source-container` | Where your CSV file lives |
| `destination-container` | Where ADF will write the output |

Set access level to **Private** for both.

### Upload the CSV

Open `source-container` → click **Upload** → select your CSV file → Upload.

> The destination container should stay **completely empty**. ADF will automatically create `output.csv` in there when the pipeline runs. You don't need to create the file manually.

For the file path in datasets:
- **Container** → `source-container`
- **Directory** → leave empty (file is directly in the container root)
- **File** → `superstore.csv`

---

## Step 3 — Create Azure Data Factory V2

> **Important:** When searching in the portal, you'll see two options — "Data Factory" and "Data Factory V1 (classic)". Always pick **Data Factory** (that's V2). V1 is retired and doesn't have the Author studio, Get Metadata activity, or trigger-based scheduling.

1. Search **Data Factory** → **Create**
2. Fill in:
   - **Resource Group** → `rg-adf-pipeline`
   - **Name** → something like `adf-superstore-pipeline`
   - **Region** → same as your Storage Account (this matters)
   - **Version** → V2
3. Click **Review + Create** → **Create**
4. Once deployed, click **Launch Studio**

The Studio has three main tabs you'll use:
- **Author** — where you build pipelines, datasets, linked services
- **Monitor** — where you watch pipeline runs and debug failures
- **Manage** — where you configure linked services and integration runtimes

---

## Step 4 — Create a Linked Service

A Linked Service is basically a saved connection string. It tells ADF how to connect to your Storage Account.

1. Go to **Manage** tab → **Linked Services** → **+ New**
2. Search **Azure Blob Storage** → Continue
3. Configure:
   - **Name** → `ls_blob_storage`
   - **Authentication** → Account Key
   - **Storage Account** → select yours from the dropdown
4. Click **Test Connection** — wait for the green ✅
5. Click **Create**

If Test Connection fails, go to your Storage Account → **Access Keys** → copy `key1` and paste it manually in the linked service.

---

## Step 5 — Create Datasets

Datasets tell ADF what the data looks like and where it lives. You need two — one for source, one for destination.

### Source Dataset

1. **Author** tab → **Datasets** → **+** → **New Dataset**
2. Choose **Azure Blob Storage** → **DelimitedText** → Continue
3. Configure:
   - **Name** → `ds_source_csv`
   - **Linked Service** → `ls_blob_storage`
   - **File path** → `source-container` / *(directory empty)* / `superstore.csv`
   - **First row as header** → ✅ checked
4. Click **OK**

### Destination Dataset

Same steps, different values:
- **Name** → `ds_destination_csv`
- **File path** → `destination-container` / *(directory empty)* / `output.csv`
- **First row as header** → ✅ checked

---

## Step 6 — Build the Pipeline

1. **Author** tab → **Pipelines** → **+** → **New Pipeline**
2. Name it `pl_copy_superstore`

### Add Get Metadata Activity

Drag **Get Metadata** from the Activities panel onto the canvas.

In **Settings** tab:
- **Dataset** → `ds_source_csv`
- **Field list** → add these three:
  - `itemName` — file name
  - `size` — file size in bytes
  - `exists` — whether the file actually exists

You don't need to add every field — these three are enough to validate the file before copying.

### Add Copy Data Activity

Drag **Copy Data** onto the canvas.

Connect them: hover over Get Metadata → drag the **green arrow** → drop it on Copy Data. This means Copy Data only runs after Get Metadata succeeds.

Configure Copy Data:
- **Source** tab → Dataset → `ds_source_csv`
- **Sink** tab → Dataset → `ds_destination_csv`

### Validate Before Running

Click **Validate** in the top bar. Fix anything it flags. Then click **Publish All** — this is different from Save. In ADF, Save keeps a draft but Publish actually deploys your changes. If you skip Publish and hit Debug, you'll get errors.

> **Save ≠ Publish.** Always Publish All before running.

---

## Step 7 — Run and Monitor the Pipeline

### Debug Run (test)

Click **Debug** in the top bar. Watch the activities at the bottom — they'll show:
- 🟡 Running
- ✅ Succeeded
- ❌ Failed (click the activity to see the exact error)

### Trigger Run (actual execution)

Once debug passes, click **Add Trigger** → **Trigger Now** → **OK**

### Monitor

Go to the **Monitor** tab → **Pipeline Runs** — you'll see your run with status **Succeeded**.

Click on the run → click individual activities to see their input/output JSON, including the metadata ADF fetched (file name, size, exists: true).

After the pipeline runs, go to `destination-container` in your Storage Account — `output.csv` will be there with the copied data.

---

## Step 8 — Assign IAM Roles

This is about giving ADF proper permissions to access your Storage Account. Since you're the Owner of your own account, you don't need to assign roles to yourself — you already have full access. The roles go to ADF's **Managed Identity**.

### Enable Managed Identity on ADF

Data Factory → **Settings** → **Managed Identity** — confirm an Object ID is showing.

### Assign Roles on Storage Account

Storage Account → **Access Control (IAM)** → **+ Add** → **Add Role Assignment**

Do this twice:

**Role 1 — Reader**
- Role → `Reader`
- Assign access to → `Managed Identity`
- Members → search your Data Factory name → Select → Review + Assign

**Role 2 — Storage Blob Data Contributor**
- Role → `Storage Blob Data Contributor`
- Assign access to → `Managed Identity`
- Members → search your Data Factory name → Select → Review + Assign

Reader lets ADF see the resource. Storage Blob Data Contributor lets it actually read and write blob data.

---

## Common Errors I Hit

**`BadRequest` error on Debug click**
This usually means something in the pipeline config is missing — dataset not set on an activity, or no field list in Get Metadata. Click Validate first, it'll tell you exactly what's wrong. Also make sure you clicked Publish All after your last change.

**Test Connection failing on Linked Service**
Go to Storage Account → Access Keys → copy key1 manually and paste it in the linked service instead of using the dropdown auth.

**Directory field confusion in Dataset**
If your CSV is directly inside the container (not in any subfolder), leave the Directory field empty. Only Container and File need to be filled. Browsing to the file handles this automatically.

---

## Repository Structure

```
azure-adf-pipeline/
├── README.md
├── data/
│   └── superstore.csv
└── screenshots/
    ├── 01-resource-group.png
    ├── 02-storage-containers.png
    ├── 03-csv-uploaded.png
    ├── 04-adf-studio.png
    ├── 05-linked-service.png
    ├── 06-datasets.png
    ├── 07-pipeline-canvas.png
    ├── 08-pipeline-execution.png
    ├── 09-monitor-output.png
    └── 10-iam-roles.png
```

---

## Key Takeaways

A few things that weren't obvious until I actually built this:

- **Region consistency matters** — putting ADF and Storage in different regions works but costs money on data transfer and adds latency. Keep everything in one region.
- **Publish All is not Save** — spent time debugging a "BadRequest" that turned out to be because changes weren't published yet.
- **Destination container should be empty** — ADF creates the output file itself. You don't pre-create it.
- **IAM roles go to ADF's Managed Identity, not to yourself** — you're already Owner. The point is giving the ADF service its own identity to access Storage securely.
- **Get Metadata + Copy Data is a pattern** — in real pipelines, you'd use Get Metadata output to conditionally branch (if file exists → copy, else → send alert). This project is the foundation of that.

---

## Architecture Summary

The pipeline follows a simple but production-relevant pattern:

1. ADF connects to Blob Storage via a Linked Service (authenticated connection)
2. Get Metadata activity validates the source file exists and retrieves its properties
3. Copy Data activity reads the source CSV and writes it to the destination container
4. IAM roles ensure ADF has the right permissions — least privilege, using Managed Identity instead of hardcoded credentials

This is the Blob → ADF → Destination pattern, which is the backbone of most real-world Azure data ingestion workflows.
