# Genre Model

This is the genre model, and classifies things like abstract, cityscape, etc (10 classes + unknown).

It has been trained using Google's efficientnet-b0 model. It has not yet been fine tuned so the accuracy is a little low.

This directory contains the trained model's <code>.safetensors</code> file and configuration file since training takes a lot of time and it saves a lot of time by saving the model.

<hr>

## Performance

**Accuracy:** 78.7% | **Macro-F1:** 0.762 | **Weighted F1:** 0.786

| Genre | Precision | Recall | F1-score |
|---|---|---|---|
| abstract_painting | 0.837 | 0.930 | 0.881 |
| cityscape | 0.659 | 0.800 | 0.723 |
| genre_painting | 0.708 | 0.626 | 0.665 | 
| illustration | 0.667 | 0.653 | 0.660 |
| landscape | 0.886 | 0.844 | 0.865 |
| nude_painting | 0.628 | 0.736 | 0.678 |
| portrait | 0.843 | 0.843 | 0.843 | 
| religious_painting | 0.804 | 0.783 | 0.793 |
| sketch_and_study | 0.673 | 0.685 | 0.679 | 
| still_life | 0.811 | 0.860 | 0.835 | 
| **Macro average** | 0.752 | 0.776 | 0.762 |
| **Weighted average** | 0.789 | 0.787 | 0.786 |

<hr>
