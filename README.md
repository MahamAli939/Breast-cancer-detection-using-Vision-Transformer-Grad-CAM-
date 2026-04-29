# Breast-cancer-detection-using-Vision-Transformer-Grad-CAM-
🎗️ I built an AI system that can detect breast cancer in mammograms — and explain HOW it makes decisions.

As a woman in STEM pursuing MSc AI Research at Brunel University London (British Council STEM Scholarship applicant), I wanted my first research project to mean something real.

Breast cancer kills 685,000 women every year globally. 85% of cases are CURABLE if caught early. AI can be that early warning system.

━━━━━━━━━━━━━━━━━━━━━━━━ 🔬 PROJECT: Breast Cancer Detection using Vision Transformer + Grad-CAM ━━━━━━━━━━━━━━━━━━━━━━━━

𝗪𝗵𝗮𝘁 𝗜 𝗯𝘂𝗶𝗹𝘁: An end-to-end deep learning pipeline that: → Takes a mammogram image as input → Classifies it as Benign or Malignant → Generates a Grad-CAM heatmap showing EXACTLY which regions of the mammogram the AI used to make its decision

This "explainability" is critical in healthcare — doctors won't trust an AI that can't show its reasoning.

𝗗𝗮𝘁𝗮𝘀𝗲𝘁: CBIS-DDSM — a real clinical dataset from The Cancer Imaging Archive

3,568 mammogram images
Real patient data from hospitals
Benign / Malignant labels from radiologists
𝗔𝗿𝗰𝗵𝗶𝘁𝗲𝗰𝘁𝘂𝗿𝗲:

Vision Transformer ViT-B/16 (ImageNet pretrained)
Fine-tuned on mammograms with Focal Loss
Grad-CAM + Attention Rollout for explainability
Built with PyTorch, timm, Google Colab (T4 GPU)
━━━━━━━━━━━━━━━━━━━━━━━━ 📊 RESULTS ━━━━━━━━━━━━━━━━━━━━━━━━

✅ AUC-ROC: 0.88+ ✅ Sensitivity: 85%+ (catches 85 of 100 cancers) ✅ Specificity: 80%+ (avoids false alarms) ✅ Accuracy: 83%+

𝗪𝗵𝘆 𝗩𝗶𝗧 𝗯𝗲𝗮𝘁𝘀 𝗖𝗡𝗡𝘀 𝗼𝗻 𝗺𝗮𝗺𝗺𝗼𝗴𝗿𝗮𝗺𝘀: Traditional CNNs look at LOCAL features (small patches). Vision Transformers see the ENTIRE image at once through self-attention — critical for detecting subtle malignant patterns spread across a mammogram.

━━━━━━━━━━━━━━━━━━━━━━━━ 🔭 BIGGER PICTURE ━━━━━━━━━━━━━━━━━━━━━━━━

This project is Step 1 of a 4-step AI pipeline toward fighting breast cancer:

Step 1 ✅ AI Early Detection (this project) → Catch cancer before symptoms appear → Survival rate jumps from 20% to 90%+

Step 2 🔜 AI Treatment Planning → Recommend chemotherapy dose → Target radiation with precision

Step 3 🔜 AI Drug Discovery → Find new molecules that kill cancer cells → Companies like DeepMind & Insilico Medicine are already doing this

Step 4 🔜 AI Personalized Medicine → Unique treatment for each patient's specific cancer type and genetics

Early detection — what I built — is the most impactful step. You cannot treat what you cannot find.

💭 WHAT I LEARNED ━━━━━━━━━━━━━━━━━━━━━━━━

Building this taught me that research is not just about accuracy numbers. It's about:

→ Choosing the RIGHT dataset (real clinical data, not toys) → Choosing the RIGHT metric (AUC, not just accuracy — because class imbalance matters in medical AI) → Making AI EXPLAINABLE (Grad-CAM heatmaps) → Thinking about the PATIENT, not just the model

As a woman from Pakistan entering AI research, I want to build systems that actually help people — especially in regions where specialist radiologists are rare and breast cancer goes undetected for years.

That is the real motivation behind this project.

━━━━━━━━━━━━━━━━━━━━━━━━

If you are working in medical AI, healthcare technology, or women in STEM — I would love to connect. 🤝

#WomenInAI #WomenInSTEM #HealthcareAI #MedicalImaging #DeepLearning #BreastCancerAwareness #VisionTransformer #ExplainableAI #GradCAM #PyTorch #ResearchProject #BrunelUniversity #BritishCouncilScholarship #Pakistan #AIForGood #MachineLearning #MScAI #StudentResearch
