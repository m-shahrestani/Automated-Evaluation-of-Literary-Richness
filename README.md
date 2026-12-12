# Automated Evaluation of Literary Richness in Persian Poetry Using LLMs  
<!--
This is a repository of the paper titled ["Automated Evaluation of Literary Richness in Persian Poetry Using Large Language Models"]().
-->
## Abstract 
<p>
Persian poetry is linguistically and artistically complex, making the automatic evaluation of its literary richness a challenging task. While existing computational approaches to Persian poetry mainly focus on structural features such as meter and rhyme, the quantitative assessment of rhetorical devices has received limited attention. This study proposes an LLM-based framework for automatically evaluating literary richness in Persian poetry through the detection of rhetorical devices. 
A dataset of approximately 400 Persian couplets was manually annotated for four rhetorical devices: Jenās (paronomasia), Morā'āt-nazir (semantic association), Tazād (antithesis), and Talmih (allusion). Four approaches—zero-shot, one-shot, few-shot, and an enhanced method—were evaluated across five language models. The enhanced method combines string-processing techniques, embedding models, and Retrieval-Augmented Generation (RAG) to improve rhetorical device detection. Results show that the enhanced approach substantially improves model performance, with Gemini 3.1 Flash-Lite achieving the highest overall accuracy of 83.81\%. Notably, Gemma 4 26B A4B IT improved from 38.46% in the zero-shot setting to 80.91% with the enhanced method. The findings demonstrate the potential of combining literary knowledge, LLMs, and complementary computational techniques for the automated evaluation of literary richness in Persian poetry.</p>

<p align="center">
  The Scope of Badi' in Persian literary sciences
</p>
<p align="center">
  <img src = "img/target.jpg"/>
</p>

## Highlights 
• We study automatic evaluation of literary Richness in Persian poetry.  
• We create a dataset of rhetorical devices including about 400 Persian couplets.  
• We present methods that are based on large language models and AI agents.  
• We conduct experiments to evaluate the performance of methods with different models.  

## Methods Architectures
The high-level structures of methods:

### Basic Approach to Using Large Language Models for Assessing Literary Richness
<p align="center">
  <img src = "img/method1.jpg"/>
</p>

### Extended Tools-Augmented Large Language Models
<p align="center">
  <img src = "img/method2.jpg"/>
</p>

### Applications in Providing Expert Feedback
<p align="center">
  <img src = "img/app1.jpg"/>
</p>

### Application in Generating Text Enriched with Literary Devices
<p align="center">
  <img src = "img/app2.jpg"/>
</p>

## Results
- [x] Check the notebooks of our experiments in [`notebooks/`](https://github.com/m-shahrestani/Automated-Evaluation-of-Literary-Richness/tree/master/notebooks).  
- [x] We acheive the following results:  

| Model | Zero-shot | ExTools LLM | Absolute Improvement | Relative Improvement |
|:---------:|:---:|:---:|:---:|:---:|
| Gemma 4 26B A4B IT | 38.46 | 80.91 | 42.45 | 110.38% |
| Kimi K2.6 | 40.74 | 79.20 | 38.46 | 94.41% |
| DeepSeek-V4-Flash | 49.00 | 78.92 | 29.91 | 61.05% |
| GPT-5 nano | 39.03 | 67.81 | 28.77 | 73.72% |
| Gemini 3.1 Flash-Lite | 71.23 | 83.81 | 12.58 | 17.66% |

*Table: Accuracy improvement of the ExTools LLM method compared with the zero-shot approach (\%).*

## Dataset 

The PPB (Persian Poetry Badi') dataset is in the file [`dataset/PPB.csv`](https://github.com/m-shahrestani/Automated-Evaluation-of-Literary-Richness/tree/master/dataset/PPB.csv).  

<p align="center">
  <img src = "img/newds.jpg"/>
</p>

## License 

MIT and CC BY 4.0  
<!--
## Reference 
```

```
-->