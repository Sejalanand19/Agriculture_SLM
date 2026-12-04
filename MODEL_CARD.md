# Model Card — Agriculture Query Classification Prototype

## Model
Base model: Qwen/Qwen2.5-0.5B-Instruct
Method: LoRA fine-tuning
Intended task: classify farmer queries into crop, query category and specific entity.

## Intended use
Research and experimental evaluation of farmer-query classification only.

## Performance on clean test
Crop accuracy: 0.6632
Crop macro-F1: 0.2064
Category accuracy: 0.7014
Category macro-F1: 0.3692

Clean test size: 1,755 Roman-script queries.
Native-script and mixed-language results are unavailable.

## Limitations
The adapter is not included in this recovered package, so inference is not
currently reproducible from these files. Dataset-derived labels were not
independently human-verified. Safety evaluation, broad language coverage,
quantized deployment and CPU speed are not verified.

## Safety
Do not use this prototype to provide pesticide dosage or chemical-use
instructions, medical/veterinary treatment, or financial advice.
Refer farmers to a KVK or Kisan Call Centre for human assistance.

## Dataset license
Not independently verified. Check the source dataset license before
redistribution or commercial use.
