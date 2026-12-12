# PPB (Persian Poetry Badi') dataset
The Persian Poetry Badi' Dataset (PPB) is a collection of 419 Persian poetic couplets annotated with rhetorical devices. It covers two main categories of Badi': verbal (Lafzi) and semantic (Ma'navi), including four rhetorical devices: Jenās (paronomasia), Morā'āt-nazir (semantic association), Tazād (antithesis), and Talmih (allusion).  

The annotations were collected from authoritative Persian literary references and educational resources. Each record contains the first and second hemistichs, poet's name, rhetorical category, device type, and corresponding rhetorical elements.

## Illustration of PPB   
<p align="center">
  <img src = "../img/newds.jpg"/>
</p>

## Distribution  
Distribution of the number of poems with the same device in the PPB 
<p align="center">
  <img src = "../img/newdschart.jpg"/>
</p>

## Files descriptions  
[`dataset/PPB.csv`](https://github.com/m-shahrestani/Automated-Evaluation-of-Literary-Richness/blob/master/dataset/PPB.csv) is the PPB dataset.  
[`dataset/info.csv`](https://github.com/m-shahrestani/Automated-Evaluation-of-Literary-Richness/blob/master/dataset/info.csv) contains the types of rhetorical devices included in the dataset and their Persian definitions.  

## Usage  
Copy the following code into a Jupyter notebook.  
```
import pandas as pd
url = "https://media.githubusercontent.com/media/m-shahrestani/Automated-Evaluation-of-Literary-Richness/master/dataset/PPB.csv"
df = pd.read_csv(url)
df
```
• *Note 1: If the first element of a rhetorical device is associated with multiple words, these words are separated by the Persian comma (،) in the Next_Elements.*  
• *Note 2: For the subject of the allusion, please refer to the Explanation column.*  

## License  

CC BY 4.0  
<!--
## Reference 
```

```
-->