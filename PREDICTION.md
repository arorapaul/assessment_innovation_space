Predictions Before Student Training

Research Question

Does the dark knowledge contained in a teacher model's soft predictions improve the performance of a smaller Bangla sentiment classifier compared with training on gold labels alone?

My expected ranking, from highest to lowest macro-F1, is:

1. S3 – Soft-label knowledge distillation
2. S4 – Modified soft-label knowledge distillation
3. S2 – Hard-label teacher supervision
4. S1 – Gold-label-only training


Rationale
1.S3 – Soft-label knowledge distillation

I predict S3 will perform best because it learns from both the gold labels and the teacher's probability distribution. Unlike hard predictions, soft probabilities can communicate information about the teacher's uncertainty and relationships between sentiment classes. This additional information may help the smaller student learn more informative decision boundaries.

2.S4 – Modified soft-label knowledge distillation

S4 to perform competitively with S3. It retains the teacher's probability for its most likely class while averaging the probabilities assigned to the other two classes. This may reduce potentially noisy distinctions between the non-top classes. However, it also removes some class-specific information, so I predict it may perform slightly below S3.

3.S2 – Hard-label teacher supervision

I predict S2 will outperform S1 because it incorporates the teacher's predicted class alongside the gold label. However, converting teacher predictions into hard labels removes information about the teacher's confidence and uncertainty. Therefore, I expect it to provide less informative supervision than S3 and S4.

3.S1 – Gold-label-only training

S1 serves as the baseline. It learns exclusively from the gold labels and does not receive additional supervision from the teacher. I predict it will perform below the distillation approaches, although it may still be competitive if the gold training data provides sufficient information.

Experimental Considerations

- These rankings are hypotheses established before student training.
- Actual performance will be evaluated using macro-F1.
- Each student approach will be evaluated across three random seeds.
- The selected temperature for S3 will also be used for S4.
- Final comparisons will consider mean macro-F1 and standard deviation, rather than relying on a single run.
- The predictions will not be changed based on observed student results.

