# AI Solution Design Report
## Domain: Healthcare — Medical Image Triage

---

## Task 1: Business Domain

**Selected Domain: Healthcare**

Healthcare was selected based on its high social impact, clear AI opportunity, and availability of structured image-based data. The reference catalog identifies medical image triage as a key business problem in this sector.

---

## Task 2: Business Problem

### Problem Statement
Radiologists and hospital staff are overwhelmed by the volume of medical scans (X-rays, CT scans, MRIs) that must be reviewed daily. Critical cases such as pneumonia, tumors, or fractures are often delayed due to manual review queues, increasing patient risk and reducing care quality.

### Users and Stakeholders
| Stakeholder | Role |
|---|---|
| Radiologists | Primary users; review flagged scans |
| Emergency Physicians | Rely on fast triage for urgent cases |
| Hospital Administrators | Track throughput and cost savings |
| Patients | Benefit from faster diagnosis |

### Current Manual Process
Radiologists manually review each scan in queue order (FIFO — first in, first out), without automated prioritisation. Reports are written manually and sent to referring physicians, a process that can take hours to days.

### Limitations of Current Process
- **Slow throughput**: Average resolution time ranges from 18–45 hours (KPI data, 2025)
- **High error rate**: Error rates averaged 4%–11% across observed months
- **Queue bottleneck**: No smart prioritisation — critical cases wait alongside routine ones
- **Radiologist fatigue**: Manual review of hundreds of scans daily leads to burnout
- **Scalability ceiling**: Monthly case volumes grew from ~2,500 to ~3,150 but staffing remained constant

---

## Task 3: AI Task Type

**Selected Type: Image Classification**

### Justification
The problem involves taking a medical image (X-ray or scan) as input and assigning it to one of several predefined clinical categories (e.g., "Normal", "Pneumonia", "Fracture", "Suspicious — Escalate"). This is a classic image classification problem:

- Input: 2D grayscale or colour medical image
- Output: Discrete category label + confidence score
- Decision: Route scan to appropriate review tier (urgent / standard / routine)

Image classification is preferred over object detection because the goal is scan-level triage categorisation, not locating specific regions within a scan (though a downstream model could do this).

---

## Task 4: Data Requirement Plan

### Type of Data
- **Primary**: Digital X-ray and CT scan images (DICOM format, converted to PNG/JPEG for model training)
- **Secondary**: Patient metadata (age, symptoms, referring physician notes)
- **Labels**: Radiologist-assigned diagnoses (historical reports)

### Structured vs. Unstructured
| Data Component | Type |
|---|---|
| Medical images | Unstructured |
| Patient metadata | Structured |
| Diagnosis labels | Structured |
| Radiologist notes | Unstructured (text) |

### Input Features
- Pixel array from scan image (normalised)
- Image resolution / modality (X-ray vs. CT)
- Patient age band (discretised)
- Scan body region (chest, abdominal, limb)

### Target Variable / Labels
- **Class label**: `[Normal, Mild-Finding, Urgent, Critical]`
- Source: Historical radiologist reports mapped to 4-tier urgency scale

### Data Collection Method
- Retrospective: Pull from hospital PACS (Picture Archiving and Communication System)
- Prospective: Label new scans with radiologist sign-off
- Augmentation: Horizontal flip, rotation, brightness variation to expand training set
- External: Public datasets (NIH ChestX-ray14, CheXpert) for pre-training

### Data Quality Risks
| Risk | Mitigation |
|---|---|
| Label inconsistency across radiologists | Inter-rater agreement review; consensus labels |
| Class imbalance (few critical cases) | Oversampling rare classes; weighted loss function |
| Low image quality / artifacts | Quality filter pipeline before training |
| Privacy / HIPAA compliance | De-identification before data use |
| Distribution shift (scanner models differ) | Normalisation + multi-site data |

---

## Task 5: Model Recommendation

**Recommended Model: CNN with Transfer Learning (e.g., DenseNet-121 or EfficientNet-B3)**

### Architecture
A pre-trained CNN backbone (trained on ImageNet or CheXpert) is fine-tuned on the hospital's labelled scan dataset. The final classification head outputs 4 urgency class probabilities via softmax.

```
Input Image (224×224)
     ↓
EfficientNet-B3 Backbone (pre-trained, fine-tuned)
     ↓
Global Average Pooling
     ↓
Dropout (0.3)
     ↓
Dense Layer (128 units, ReLU)
     ↓
Softmax Output (4 classes)
```

### Why This Model?
| Reason | Detail |
|---|---|
| Pre-trained weights | Transfer learning from CheXpert gives strong feature initialisation for medical images |
| Proven in healthcare | DenseNet / EfficientNet dominate radiology AI benchmarks |
| Efficient inference | EfficientNet-B3 balances accuracy and speed for real-time triage |
| Small data friendly | Transfer learning performs well even with 10k–50k images |
| Interpretability | Grad-CAM can generate heatmaps for radiologist review |

### Alternative
- **Transformer-based model (Vision Transformer / BioViL-T)**: Higher accuracy on large datasets but requires more data and compute; recommended as a future upgrade after sufficient data accumulation.

---

## Task 6: Evaluation Plan

### Technical Metrics
| Metric | Target | Rationale |
|---|---|---|
| Recall (Sensitivity) | ≥ 95% on Critical class | Missing a critical case is a patient safety risk |
| Precision | ≥ 80% overall | Limit false urgency flags that drain radiologist time |
| AUC-ROC | ≥ 0.92 | Overall discrimination ability across classes |
| F1-Score | ≥ 0.88 (weighted) | Balance across class imbalance |

### Business Metrics
Based on KPI baseline data (2025):
| Metric | Baseline | Target with AI |
|---|---|---|
| Avg resolution time | 28.9 hours | ≤ 15 hours |
| Error rate | 6.95% | ≤ 3.5% |
| Manual processing hours/month | ~454 hours | ≤ 250 hours |
| Customer satisfaction score | 7.1 / 10 | ≥ 8.5 / 10 |

### Possible Failure Cases
- Model flags a normal scan as critical (false positive) → radiologist overload
- Model misses a pneumonia case (false negative) → patient safety risk
- Model trained on one hospital underperforms at another (distribution shift)
- Grad-CAM heatmap misleads radiologist into wrong region

### Human Review / Validation
- All `Critical` predictions reviewed by radiologist before acting
- Monthly clinical audit: random sample of 200 scans reviewed by panel
- Quarterly model retraining with newly labelled data
- Mandatory human sign-off on all final diagnoses — AI assists, never decides

---

## Task 7: Responsible AI Considerations

### 1. Bias in Data
Training data from a single hospital may not reflect demographic diversity. Models may underperform on underrepresented groups (age, gender, ethnicity). **Mitigation**: Use diverse multi-site datasets; disaggregate performance metrics by subgroup.

### 2. Incorrect Predictions (Clinical Risk)
An incorrect "Normal" label for a critical condition could delay life-saving treatment. **Mitigation**: Set high-recall thresholds for the Critical class; require human radiologist sign-off on all urgent cases.

### 3. Privacy Concerns
Medical scans contain identifiable biometric information. Misuse or breach would violate HIPAA/GDPR. **Mitigation**: Data de-identification before use; encrypted storage; role-based access control; audit logs.

### 4. Over-reliance on AI
Radiologists may begin to defer to the AI rather than applying independent clinical judgement. **Mitigation**: AI is presented as a "triage assistant," not a diagnosis tool. Training sessions to reinforce critical evaluation of AI outputs.

### 5. Impact on Radiologist Workforce
AI triage may reduce demand for routine review work. **Mitigation**: Reframe AI as augmentation; shift radiologist focus to complex cases and quality review roles.

### 6. Need for Human Oversight
AI systems in clinical settings must remain under physician governance. **Mitigation**: Maintain a clinical AI governance committee; require regulatory clearance (FDA 510(k) or CE marking); conduct post-deployment monitoring.

### 7. Transparency and Explainability
Clinical staff must understand why a scan was flagged. **Mitigation**: Implement Grad-CAM visualisation; provide confidence scores alongside predictions; document model limitations in clinical handover notes.

---

## Task 8: Final Solution Summary

### Problem
Hospital radiology departments cannot efficiently triage the growing volume of medical scans (2,500–3,150 per month). Manual FIFO review results in delayed diagnosis of critical cases, high error rates (up to 11%), and high resolution times (up to 45 hours).

### Proposed AI Solution
An AI-powered **Medical Image Triage System** using a fine-tuned CNN (EfficientNet-B3) that:
1. Automatically classifies incoming scans into 4 urgency tiers
2. Re-orders the radiologist queue with critical cases surfaced first
3. Provides visual explanations (Grad-CAM heatmaps) alongside each prediction

### Required Data
- Historical labelled X-ray and scan images (DICOM → PNG)
- Patient metadata (age, scan region, modality)
- Radiologist-annotated urgency labels
- Supplemented with public medical image datasets (NIH ChestX-ray14, CheXpert)

### Model Recommendation
**EfficientNet-B3 with transfer learning** fine-tuned on hospital data. Grad-CAM for explainability. Deployed as a lightweight REST API integrated with the hospital's PACS / RIS systems.

### Expected Business Impact
| KPI | Before AI | After AI (Projected) |
|---|---|---|
| Avg resolution time | 28.9 hours | ≤ 15 hours |
| Error rate | 6.95% | ≤ 3.5% |
| Manual hours/month | ~454 hours | ~250 hours |
| Patient satisfaction | 7.1 / 10 | ≥ 8.5 / 10 |
| Critical case delay | Queued randomly | Surfaced within minutes |

### Risks and Mitigation Plan
| Risk | Mitigation |
|---|---|
| False negatives (missed critical) | High-recall threshold; mandatory human review of Critical predictions |
| Demographic bias | Multi-site, diverse training data; subgroup performance monitoring |
| Privacy breach | De-identification; HIPAA-compliant storage; access controls |
| Over-reliance | AI positioned as assistant; clinical governance committee |
| Distribution shift | Quarterly retraining; multi-hospital validation |

---

*Report prepared for Part 4: AI Solution Design Assignment*
*Data sources: ai_usecase_reference_catalog.csv, business_kpi_sample.csv*
