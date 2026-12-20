---
title: "Blog 3"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# IMPROVING FACE SEARCH ACCURACY WITH AMAZON REKOGNITION USER VECTORS

> Summary, architectural analysis, and hands-on lab based on the original article **"Improve accuracy of Amazon Rekognition Face Search with user vectors"** (AWS Machine Learning Blog, by Arik Porat and Eliran Efron).  
> Source: <https://aws.amazon.com/blogs/machine-learning/improve-accuracy-of-amazon-rekognition-face-search-with-user-vectors/>

---

## 1. Background: Face Search and Vector-Based Identity

**Amazon Rekognition** is a fully managed AWS Computer Vision service that enables face detection, analysis, and search via API without training or operating custom deep learning models.

In identity verification (IDV), attendance tracking, and access control systems, Rekognition operates around **Collections**:
- During user enrollment, the `IndexFaces` API extracts geometric facial features into a **mathematical feature vector (face vector)** identified by a `FaceId` and stores it inside a Collection **without retaining the original image file**.
- During recognition, Rekognition converts the query face into a temporary vector and computes a `Similarity` score against the stored vectors.

---

## 2. Previous Challenges with Single Face Vectors

Before **User Vectors**, traditional face search systems stored and matched against individual face vectors (one vector per photo). This approach introduced three practical limitations:

- **Sensitivity to real-world variations:** Lighting conditions, head poses, camera sharpness, expressions, eyewear, or aging can vary noticeably across photos. Relying on a single vector increases the likelihood of similarity scores dropping below threshold (*false non-matches*).
- **Duplicate match results:** Enrolling 3–5 photos of the same person and calling `SearchFacesByImage` returns 3–5 separate `FaceMatches` entries for that single individual. Application code must manually deduplicate, group, and rank those records.
- **Security vs. usability trade-off:** Lowering `FaceMatchThreshold` to accept challenging angles raises the risk of *false positives* against other users.

---

## 3. What Are Amazon Rekognition User Vectors?

**User Vectors** allow you to aggregate multiple face vectors (up to **100 face vectors**) of the same individual into **one unified representation (user vector)** associated with a `UserId` inside a Collection.

| Criteria | Single Face Search (`SearchFacesByImage`) | User Vector Search (`SearchUsersByImage`) |
|---|---|---|
| **Storage & Matching Unit** | Individual `FaceId` (1 photo = 1 vector) | `UserId` aggregating multiple `FaceId`s (up to 100 faces/user) |
| **API Output** | List of `FaceMatches` (prone to duplicate entries per person) | Clean list of `UserMatches` keyed by `UserId` (`ACTIVE` / `UPDATING` / `CREATING`) |
| **Tolerance to Variations** | Dependent on the angle and quality of each single reference photo | Combines diverse poses, lighting, and accessories into a stronger composite profile |
| **Mis-association Guardrail** | No cross-check between faces during indexing | `AssociateFaces` enforces `UserMatchThreshold` (default `75`) to reject mismatched faces |

### Core API Workflow for User Vectors

1. **`CreateCollection`**: Initializes a Regional container for storing face and user vectors (using Face Model Version `7.0` in this lab).
2. **`IndexFaces`**: Extracts a face vector from each enrollment image and returns a `FaceId`.
3. **`CreateUser`**: Creates a logical user entity with a unique `UserId` (up to 128 characters).
4. **`AssociateFaces`**: Links one or more `FaceId`s to a `UserId` so Rekognition aggregates them into a **User Vector**.
5. **`SearchUsersByImage`**: Matches a query image against aggregated User Vectors rather than standalone face vectors.
6. **Lifecycle Management APIs:** `DisassociateFaces`, `DeleteUser`, `ListUsers`, `ListFaces`, and `DeleteCollection`.

---

## 4. Enrollment and Recognition Workflow

![Face recognition pipeline with Amazon Rekognition User Vectors](/images/blog3/pipeline-en.png)
*Figure: 8-step pipeline for User Vector enrollment, parallel search comparison, and resource cleanup*

```text
[PHASE 1: USER VECTOR ENROLLMENT (index_user.py)]
  Sample Images 1..N (diverse angles & lighting)
        │  (Normalized to RGB + JPEG via Pillow)
        ▼
  Rekognition: IndexFaces ──▶ FaceId_1, FaceId_2, FaceId_3
        │
        ▼
  Rekognition: CreateUser ("Keria") + AssociateFaces (UserMatchThreshold = 75.0)
        │
        ▼
  [Aggregated User Vector inside Collection "blog3-face-lab"]

---------------------------------------------------------------------

[PHASE 2: SEARCH & COMPARISON (analyze_face.py + draw_face_bbox.py)]
  Query Image (test_face.jpg)
        ├──▶ SearchFacesByImage ──▶ 3 FaceMatches (Single Face Vector)
        └──▶ SearchUsersByImage ──▶ 1 UserMatch   (User Vector)
                │
                ▼
  outputs/result.json (UserId, Similarity, BoundingBox 0.0–1.0)
                │
                ▼
  Convert BoundingBox to pixels (Pillow) ──▶ outputs/result_bbox.jpg
```

---

## 5. Key Considerations

1. **Bounding Box Coordinate Mapping:** Rekognition returns normalized ratios in `[0.0, 1.0]` using `Left`, `Top`, `Width`, and `Height`. When rendering boxes with Pillow, convert them to pixel coordinates: `x1 = Left * W`, `y1 = Top * H`, `x2 = (Left + Width) * W`, `y2 = (Top + Height) * H`.
2. **Prevent Polluted User Vectors via `UserMatchThreshold`:** Always enforce a sensible `UserMatchThreshold` (default `75.0`) when calling `AssociateFaces` so a mismatched face cannot be accidentally merged into another person's profile.
3. **Avoid Storing PII Directly in `UserId`:** `UserId` only accepts standard characters (`[a-zA-Z0-9_.\-:]+`). In production architectures (e.g., AWS Lambda + Amazon DynamoDB), store an opaque identifier in `UserId` and map display names or personal metadata in DynamoDB.
4. **AWS Free Tier Quotas:** During the first 12 months of AWS Free Tier, Amazon Rekognition Image includes **5,000 free images/month** and **1,000 free face vectors/month**. Always clean up test Collections with `DeleteCollection` afterward.
5. **CLI/SDK-Driven Inspection:** Unlike EC2 or S3, the Amazon Rekognition web console focuses on *Try Demo* and *Custom Labels* and does not provide a Collection browser UI; Collections, faces, and users are inspected via AWS CLI (`list-collections`, `list-faces`, `list-users`) or SDKs.

---

## 6. Hands-on Implementation

- **Environment:**
  - **Region:** `us-east-1` (US East - N. Virginia).
  - **Tools & Libraries:** `Python 3.10.10`, `boto3`, `Pillow`, `aws-cli/2.43.4` (authenticated via IAM User `blog3-rekognition-lab`).
  - **Collection & Model:** `blog3-face-lab`, `FaceModelVersion: 7.0`.
  - **Actual Cost:** `$0.00` (covered within Amazon Rekognition Image Free Tier).

- **Execution Steps:**
  1. **Prepared sample dataset:** Gathered 3 portrait photos of the same person (`user1_1.jpg`, `user1_2.jpg`, `user1_3.jpg`) with different angles/lighting, plus 1 query image `test_face.jpg` (wearing glasses at a slight side angle).
  2. **Created Collection and User Vector (`index_user.py`):**
     - Used `Pillow` to convert images to `RGB`, resize within `1024 x 1024`, and encode as JPEG (`quality=90`) to send directly as raw `Bytes` without requiring an intermediate S3 bucket.
     - Created collection `blog3-face-lab` via `create_collection`.
     - Indexed the 3 sample photos via `index_faces`, obtaining 3 `FaceId`s with face detection confidence above `99.99%`.
     - Created `UserId="Keria"` via `create_user` and grouped all 3 `FaceId`s via `associate_faces` (`UserMatchThreshold=75.0`).
  3. **Verified AWS resources via AWS CLI:**
     - Ran `aws rekognition list-collections --region us-east-1` confirming `blog3-face-lab` (`FaceModelVersions: ["7.0"]`).
     - Ran `aws rekognition list-faces --collection-id blog3-face-lab --region us-east-1` confirming all 3 `FaceId`s are linked to `"UserId": "Keria"`.
     - Ran `aws rekognition list-users --collection-id blog3-face-lab --region us-east-1` confirming `"UserId": "Keria"` with `"UserStatus": "ACTIVE"`.
  4. **Ran parallel search comparison (`analyze_face.py`) & visualization (`draw_face_bbox.py`):**
     - Invoked both `search_faces_by_image` (`FaceMatchThreshold=70.0`, `MaxFaces=3`) and `search_users_by_image` (`UserMatchThreshold=70.0`, `MaxUsers=3`) on `test_face.jpg` (`736 x 981`, `245,801 bytes`).
     - Saved structured comparison results to `outputs/result.json` and rendered the bounding box and comparison label onto `outputs/result_bbox.jpg` using `Pillow`.
  5. **Cleanup:** Executed `aws rekognition delete-collection --collection-id blog3-face-lab --region us-east-1` after testing to remove all stored face and user vectors.

- **Observed Outputs (Actual Run):**

  1. Enrollment output (`index_user.py`):
     ```text
     Đã tạo collection: blog3-face-lab
     Đã index user1_1.jpg -> FaceId: d659329a-fb32-4018-bf03-49875f7532a7
     Đã index user1_2.jpg -> FaceId: e2bc9c50-7f11-4fd6-b591-bb4802911804
     Đã index user1_3.jpg -> FaceId: 649c8924-2365-444f-8f7e-01722f5f8a81
     Đã tạo User: Keria
     AssociatedFaces: 3
     Unsuccessful: []
     ```

  2. AWS CLI verification (`list-collections`, `list-users`):
     ```json
     {
         "CollectionIds": [
             "blog3-face-lab"
         ],
         "FaceModelVersions": [
             "7.0"
         ]
     }
     ```
     ```json
     {
         "Users": [
             {
                 "UserId": "Keria",
                 "UserStatus": "ACTIVE"
             }
         ]
     }
     ```
     *(All 3 records returned by `list-faces` reported face detection `Confidence` between `99.994%` and `99.9999%`, all associated with `"UserId": "Keria"`.)*

  3. Comparison JSON (`outputs/result.json` from `analyze_face.py`):
     ```json
     {
       "source": "amazon-rekognition",
       "collection_id": "blog3-face-lab",
       "faces": [
         {
           "user_id": "Keria",
           "user_similarity": 99.99,
           "single_face_similarity": 99.99,
           "bbox": {
             "Width": 0.22064441442489624,
             "Height": 0.2034011334180832,
             "Left": 0.3724493086338043,
             "Top": 0.2041245698928833
           }
         }
       ],
       "raw_face_matches_count": 3,
       "raw_user_matches_count": 1
     }
     ```

  ![Face recognition output comparing User Vector vs Single Face Vector](/images/blog3/result_bbox.jpg)
  *Figure 1: Rendered `result_bbox.jpg` showing face bounding box and `User: 100.0% | Face: 100.0%` (rounded from `99.99%`)*

- **Encountered Issues & Observations:**
  - *No Collection browser in Rekognition Web Console:* Unlike EC2 or S3, the Amazon Rekognition console does not display `blog3-face-lab` or individual `FaceId`s in a table view. Verification is performed through AWS CLI (`list-collections`, `list-faces`, `list-users`), while API execution metrics and audit trails can be monitored in **CloudWatch Metrics (`AWS/Rekognition` -> `SuccessfulRequestCount`)** and **CloudTrail Event history**.
  - *Coordinate format and label rounding:* Transitioning from `[x1, y1, x2, y2]` (`0–1000` scale) to Rekognition's `{Left, Top, Width, Height}` (`0.0–1.0` scale) required updating the bounding-box converter, and formatting `99.99%` with `.1f%` rounds up to `100.0%` on the image label—making `result.json` essential for exact metric comparison.

---

## 7. Personal Insights

- **Cleaner API Semantics for Applications:**  
  An immediate takeaway from the JSON output is `raw_face_matches_count: 3` versus `raw_user_matches_count: 1`. With single face search, matching against 3 enrolled photos returned 3 duplicate records for one person. `SearchUsersByImage` collapses that complexity server-side and returns a single `UserId` match, eliminating custom deduplication code.
- **Where User Vectors Deliver the Highest Value:**  
  On a sharp, well-lit test image (`736 x 981`), both approaches scored `99.99%`. The true advantage of User Vectors surfaces on difficult edge cases (steep head turns, dim lighting, glasses, appearance changes) and in large-scale directories where a single reference vector is far more likely to miss a valid user.
- **Biometric Privacy & FinOps:**  
  Because Rekognition Collections persist mathematical embeddings rather than raw image files (and images can be sent directly via `Bytes` without long-term S3 storage), PII exposure is minimized. Paired with AWS Free Tier (**5,000 images/month** and **1,000 face vectors/month** for 12 months), this architecture enables smart check-in or internal verification prototypes at `$0.00` initial cost.

---

## 8. References

- [Improve accuracy of Amazon Rekognition Face Search with user vectors (AWS Machine Learning Blog)](https://aws.amazon.com/blogs/machine-learning/improve-accuracy-of-amazon-rekognition-face-search-with-user-vectors/)
- [AWS Samples – rekognition-user-vectors (GitHub)](https://github.com/aws-samples/rekognition-user-vectors)
- [Searching for users in a collection (Amazon Rekognition Developer Guide)](https://docs.aws.amazon.com/rekognition/latest/dg/search-user-in-collection-procedure.html)
- [Amazon Rekognition Pricing & AWS Free Tier](https://aws.amazon.com/rekognition/pricing/)
- AWS Study Group post: <https://www.facebook.com/share/p/1A45HaBzqC/>
