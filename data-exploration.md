```python
import kagglehub

# Download latest version
path = kagglehub.dataset_download("dylanjcastillo/7k-books-with-metadata")

print("Path to dataset files:", path)
```

    Downloading from https://www.kaggle.com/api/v1/datasets/download/dylanjcastillo/7k-books-with-metadata?dataset_version_number=3...
    

    100%|██████████| 1.47M/1.47M [00:02<00:00, 740kB/s]

    Extracting files...
    Path to dataset files: C:\Users\KIIT\.cache\kagglehub\datasets\dylanjcastillo\7k-books-with-metadata\versions\3
    

    
    


```python
import pandas as pd
```


```python
books=pd.read_csv(f"{path}/books.csv")
```


```python
books
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>isbn13</th>
      <th>isbn10</th>
      <th>title</th>
      <th>subtitle</th>
      <th>authors</th>
      <th>categories</th>
      <th>thumbnail</th>
      <th>description</th>
      <th>published_year</th>
      <th>average_rating</th>
      <th>num_pages</th>
      <th>ratings_count</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>9780002005883</td>
      <td>0002005883</td>
      <td>Gilead</td>
      <td>NaN</td>
      <td>Marilynne Robinson</td>
      <td>Fiction</td>
      <td>http://books.google.com/books/content?id=KQZCP...</td>
      <td>A NOVEL THAT READERS and critics have been eag...</td>
      <td>2004.0</td>
      <td>3.85</td>
      <td>247.0</td>
      <td>361.0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>9780002261982</td>
      <td>0002261987</td>
      <td>Spider's Web</td>
      <td>A Novel</td>
      <td>Charles Osborne;Agatha Christie</td>
      <td>Detective and mystery stories</td>
      <td>http://books.google.com/books/content?id=gA5GP...</td>
      <td>A new 'Christie for Christmas' -- a full-lengt...</td>
      <td>2000.0</td>
      <td>3.83</td>
      <td>241.0</td>
      <td>5164.0</td>
    </tr>
    <tr>
      <th>2</th>
      <td>9780006163831</td>
      <td>0006163831</td>
      <td>The One Tree</td>
      <td>NaN</td>
      <td>Stephen R. Donaldson</td>
      <td>American fiction</td>
      <td>http://books.google.com/books/content?id=OmQaw...</td>
      <td>Volume Two of Stephen Donaldson's acclaimed se...</td>
      <td>1982.0</td>
      <td>3.97</td>
      <td>479.0</td>
      <td>172.0</td>
    </tr>
    <tr>
      <th>3</th>
      <td>9780006178736</td>
      <td>0006178731</td>
      <td>Rage of angels</td>
      <td>NaN</td>
      <td>Sidney Sheldon</td>
      <td>Fiction</td>
      <td>http://books.google.com/books/content?id=FKo2T...</td>
      <td>A memorable, mesmerizing heroine Jennifer -- b...</td>
      <td>1993.0</td>
      <td>3.93</td>
      <td>512.0</td>
      <td>29532.0</td>
    </tr>
    <tr>
      <th>4</th>
      <td>9780006280897</td>
      <td>0006280897</td>
      <td>The Four Loves</td>
      <td>NaN</td>
      <td>Clive Staples Lewis</td>
      <td>Christian life</td>
      <td>http://books.google.com/books/content?id=XhQ5X...</td>
      <td>Lewis' work on the nature of love divides love...</td>
      <td>2002.0</td>
      <td>4.15</td>
      <td>170.0</td>
      <td>33684.0</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>6805</th>
      <td>9788185300535</td>
      <td>8185300534</td>
      <td>I Am that</td>
      <td>Talks with Sri Nisargadatta Maharaj</td>
      <td>Sri Nisargadatta Maharaj;Sudhakar S. Dikshit</td>
      <td>Philosophy</td>
      <td>http://books.google.com/books/content?id=Fv_JP...</td>
      <td>This collection of the timeless teachings of o...</td>
      <td>1999.0</td>
      <td>4.51</td>
      <td>531.0</td>
      <td>104.0</td>
    </tr>
    <tr>
      <th>6806</th>
      <td>9788185944609</td>
      <td>8185944601</td>
      <td>Secrets Of The Heart</td>
      <td>NaN</td>
      <td>Khalil Gibran</td>
      <td>Mysticism</td>
      <td>http://books.google.com/books/content?id=XcrVp...</td>
      <td>NaN</td>
      <td>1993.0</td>
      <td>4.08</td>
      <td>74.0</td>
      <td>324.0</td>
    </tr>
    <tr>
      <th>6807</th>
      <td>9788445074879</td>
      <td>8445074873</td>
      <td>Fahrenheit 451</td>
      <td>NaN</td>
      <td>Ray Bradbury</td>
      <td>Book burning</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>2004.0</td>
      <td>3.98</td>
      <td>186.0</td>
      <td>5733.0</td>
    </tr>
    <tr>
      <th>6808</th>
      <td>9789027712059</td>
      <td>9027712050</td>
      <td>The Berlin Phenomenology</td>
      <td>NaN</td>
      <td>Georg Wilhelm Friedrich Hegel</td>
      <td>History</td>
      <td>http://books.google.com/books/content?id=Vy7Sk...</td>
      <td>Since the three volume edition ofHegel's Philo...</td>
      <td>1981.0</td>
      <td>0.00</td>
      <td>210.0</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>6809</th>
      <td>9789042003408</td>
      <td>9042003405</td>
      <td>'I'm Telling You Stories'</td>
      <td>Jeanette Winterson and the Politics of Reading</td>
      <td>Helena Grice;Tim Woods</td>
      <td>Literary Criticism</td>
      <td>http://books.google.com/books/content?id=2lVyR...</td>
      <td>This is a jubilant and rewarding collection of...</td>
      <td>1998.0</td>
      <td>3.70</td>
      <td>136.0</td>
      <td>10.0</td>
    </tr>
  </tbody>
</table>
<p>6810 rows × 12 columns</p>
</div>




```python
import seaborn as sns
import matplotlib.pyplot as plt
```


```python
ax=plt.axes()
sns.heatmap(books.isna().transpose(), cbar=False, ax=ax)
plt.xlabel("Columns")
plt.ylabel("Book Title")
plt.show()
```


    
![png](data-exploration_files/data-exploration_5_0.png)
    



```python
import numpy as np
books["missing_description"] = np.where(books["description"].isna() == True, 1, 0)
books["age_of_books"]= 2025 - books["published_year"]
```


```python
columns_of_interest = ["num_pages", "age_of_books", "missing_description", "average_rating"]
correlation_matrix = books[columns_of_interest].corr(method="spearman")
sns.set_theme(style="white")
plt.figure(figsize=(8,6))
heatmap=sns.heatmap(correlation_matrix, annot=True,fmt=".2f", cmap="coolwarm",
                    cbar_kws={"label": "Spearman Correlation"})
heatmap.set_title("Correlation Heatmap")
plt.show()
```


    
![png](data-exploration_files/data-exploration_7_0.png)
    



```python
book_missing = books[(~books["description"].isna()) &
                     ~(books["num_pages"].isna()) &
                     ~(books["average_rating"].isna()) &
                     ~(books["published_year"].isna())]
```


```python
book_missing
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>isbn13</th>
      <th>isbn10</th>
      <th>title</th>
      <th>subtitle</th>
      <th>authors</th>
      <th>categories</th>
      <th>thumbnail</th>
      <th>description</th>
      <th>published_year</th>
      <th>average_rating</th>
      <th>num_pages</th>
      <th>ratings_count</th>
      <th>missing_description</th>
      <th>age_of_books</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>9780002005883</td>
      <td>0002005883</td>
      <td>Gilead</td>
      <td>NaN</td>
      <td>Marilynne Robinson</td>
      <td>Fiction</td>
      <td>http://books.google.com/books/content?id=KQZCP...</td>
      <td>A NOVEL THAT READERS and critics have been eag...</td>
      <td>2004.0</td>
      <td>3.85</td>
      <td>247.0</td>
      <td>361.0</td>
      <td>0</td>
      <td>21.0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>9780002261982</td>
      <td>0002261987</td>
      <td>Spider's Web</td>
      <td>A Novel</td>
      <td>Charles Osborne;Agatha Christie</td>
      <td>Detective and mystery stories</td>
      <td>http://books.google.com/books/content?id=gA5GP...</td>
      <td>A new 'Christie for Christmas' -- a full-lengt...</td>
      <td>2000.0</td>
      <td>3.83</td>
      <td>241.0</td>
      <td>5164.0</td>
      <td>0</td>
      <td>25.0</td>
    </tr>
    <tr>
      <th>2</th>
      <td>9780006163831</td>
      <td>0006163831</td>
      <td>The One Tree</td>
      <td>NaN</td>
      <td>Stephen R. Donaldson</td>
      <td>American fiction</td>
      <td>http://books.google.com/books/content?id=OmQaw...</td>
      <td>Volume Two of Stephen Donaldson's acclaimed se...</td>
      <td>1982.0</td>
      <td>3.97</td>
      <td>479.0</td>
      <td>172.0</td>
      <td>0</td>
      <td>43.0</td>
    </tr>
    <tr>
      <th>3</th>
      <td>9780006178736</td>
      <td>0006178731</td>
      <td>Rage of angels</td>
      <td>NaN</td>
      <td>Sidney Sheldon</td>
      <td>Fiction</td>
      <td>http://books.google.com/books/content?id=FKo2T...</td>
      <td>A memorable, mesmerizing heroine Jennifer -- b...</td>
      <td>1993.0</td>
      <td>3.93</td>
      <td>512.0</td>
      <td>29532.0</td>
      <td>0</td>
      <td>32.0</td>
    </tr>
    <tr>
      <th>4</th>
      <td>9780006280897</td>
      <td>0006280897</td>
      <td>The Four Loves</td>
      <td>NaN</td>
      <td>Clive Staples Lewis</td>
      <td>Christian life</td>
      <td>http://books.google.com/books/content?id=XhQ5X...</td>
      <td>Lewis' work on the nature of love divides love...</td>
      <td>2002.0</td>
      <td>4.15</td>
      <td>170.0</td>
      <td>33684.0</td>
      <td>0</td>
      <td>23.0</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>6803</th>
      <td>9788173031014</td>
      <td>8173031010</td>
      <td>Journey to the East</td>
      <td>NaN</td>
      <td>Hermann Hesse</td>
      <td>Adventure stories</td>
      <td>http://books.google.com/books/content?id=rq6JP...</td>
      <td>This book tells the tale of a man who goes on ...</td>
      <td>2002.0</td>
      <td>3.70</td>
      <td>175.0</td>
      <td>24.0</td>
      <td>0</td>
      <td>23.0</td>
    </tr>
    <tr>
      <th>6804</th>
      <td>9788179921623</td>
      <td>817992162X</td>
      <td>The Monk Who Sold His Ferrari: A Fable About F...</td>
      <td>NaN</td>
      <td>Robin Sharma</td>
      <td>Health &amp; Fitness</td>
      <td>http://books.google.com/books/content?id=c_7mf...</td>
      <td>Wisdom to Create a Life of Passion, Purpose, a...</td>
      <td>2003.0</td>
      <td>3.82</td>
      <td>198.0</td>
      <td>1568.0</td>
      <td>0</td>
      <td>22.0</td>
    </tr>
    <tr>
      <th>6805</th>
      <td>9788185300535</td>
      <td>8185300534</td>
      <td>I Am that</td>
      <td>Talks with Sri Nisargadatta Maharaj</td>
      <td>Sri Nisargadatta Maharaj;Sudhakar S. Dikshit</td>
      <td>Philosophy</td>
      <td>http://books.google.com/books/content?id=Fv_JP...</td>
      <td>This collection of the timeless teachings of o...</td>
      <td>1999.0</td>
      <td>4.51</td>
      <td>531.0</td>
      <td>104.0</td>
      <td>0</td>
      <td>26.0</td>
    </tr>
    <tr>
      <th>6808</th>
      <td>9789027712059</td>
      <td>9027712050</td>
      <td>The Berlin Phenomenology</td>
      <td>NaN</td>
      <td>Georg Wilhelm Friedrich Hegel</td>
      <td>History</td>
      <td>http://books.google.com/books/content?id=Vy7Sk...</td>
      <td>Since the three volume edition ofHegel's Philo...</td>
      <td>1981.0</td>
      <td>0.00</td>
      <td>210.0</td>
      <td>0.0</td>
      <td>0</td>
      <td>44.0</td>
    </tr>
    <tr>
      <th>6809</th>
      <td>9789042003408</td>
      <td>9042003405</td>
      <td>'I'm Telling You Stories'</td>
      <td>Jeanette Winterson and the Politics of Reading</td>
      <td>Helena Grice;Tim Woods</td>
      <td>Literary Criticism</td>
      <td>http://books.google.com/books/content?id=2lVyR...</td>
      <td>This is a jubilant and rewarding collection of...</td>
      <td>1998.0</td>
      <td>3.70</td>
      <td>136.0</td>
      <td>10.0</td>
      <td>0</td>
      <td>27.0</td>
    </tr>
  </tbody>
</table>
<p>6507 rows × 14 columns</p>
</div>




```python
book_missing["categories"].value_counts().reset_index().sort_values("count", ascending=False)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>categories</th>
      <th>count</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Fiction</td>
      <td>2523</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Juvenile Fiction</td>
      <td>534</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Biography &amp; Autobiography</td>
      <td>391</td>
    </tr>
    <tr>
      <th>3</th>
      <td>History</td>
      <td>258</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Literary Criticism</td>
      <td>164</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>526</th>
      <td>English essays</td>
      <td>1</td>
    </tr>
    <tr>
      <th>527</th>
      <td>Inventions</td>
      <td>1</td>
    </tr>
    <tr>
      <th>528</th>
      <td>Building laws</td>
      <td>1</td>
    </tr>
    <tr>
      <th>529</th>
      <td>LITERARY CRITICISM</td>
      <td>1</td>
    </tr>
    <tr>
      <th>464</th>
      <td>College stories</td>
      <td>1</td>
    </tr>
  </tbody>
</table>
<p>531 rows × 2 columns</p>
</div>




```python
book_missing
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>isbn13</th>
      <th>isbn10</th>
      <th>title</th>
      <th>subtitle</th>
      <th>authors</th>
      <th>categories</th>
      <th>thumbnail</th>
      <th>description</th>
      <th>published_year</th>
      <th>average_rating</th>
      <th>num_pages</th>
      <th>ratings_count</th>
      <th>missing_description</th>
      <th>age_of_books</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>9780002005883</td>
      <td>0002005883</td>
      <td>Gilead</td>
      <td>NaN</td>
      <td>Marilynne Robinson</td>
      <td>Fiction</td>
      <td>http://books.google.com/books/content?id=KQZCP...</td>
      <td>A NOVEL THAT READERS and critics have been eag...</td>
      <td>2004.0</td>
      <td>3.85</td>
      <td>247.0</td>
      <td>361.0</td>
      <td>0</td>
      <td>21.0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>9780002261982</td>
      <td>0002261987</td>
      <td>Spider's Web</td>
      <td>A Novel</td>
      <td>Charles Osborne;Agatha Christie</td>
      <td>Detective and mystery stories</td>
      <td>http://books.google.com/books/content?id=gA5GP...</td>
      <td>A new 'Christie for Christmas' -- a full-lengt...</td>
      <td>2000.0</td>
      <td>3.83</td>
      <td>241.0</td>
      <td>5164.0</td>
      <td>0</td>
      <td>25.0</td>
    </tr>
    <tr>
      <th>2</th>
      <td>9780006163831</td>
      <td>0006163831</td>
      <td>The One Tree</td>
      <td>NaN</td>
      <td>Stephen R. Donaldson</td>
      <td>American fiction</td>
      <td>http://books.google.com/books/content?id=OmQaw...</td>
      <td>Volume Two of Stephen Donaldson's acclaimed se...</td>
      <td>1982.0</td>
      <td>3.97</td>
      <td>479.0</td>
      <td>172.0</td>
      <td>0</td>
      <td>43.0</td>
    </tr>
    <tr>
      <th>3</th>
      <td>9780006178736</td>
      <td>0006178731</td>
      <td>Rage of angels</td>
      <td>NaN</td>
      <td>Sidney Sheldon</td>
      <td>Fiction</td>
      <td>http://books.google.com/books/content?id=FKo2T...</td>
      <td>A memorable, mesmerizing heroine Jennifer -- b...</td>
      <td>1993.0</td>
      <td>3.93</td>
      <td>512.0</td>
      <td>29532.0</td>
      <td>0</td>
      <td>32.0</td>
    </tr>
    <tr>
      <th>4</th>
      <td>9780006280897</td>
      <td>0006280897</td>
      <td>The Four Loves</td>
      <td>NaN</td>
      <td>Clive Staples Lewis</td>
      <td>Christian life</td>
      <td>http://books.google.com/books/content?id=XhQ5X...</td>
      <td>Lewis' work on the nature of love divides love...</td>
      <td>2002.0</td>
      <td>4.15</td>
      <td>170.0</td>
      <td>33684.0</td>
      <td>0</td>
      <td>23.0</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>6803</th>
      <td>9788173031014</td>
      <td>8173031010</td>
      <td>Journey to the East</td>
      <td>NaN</td>
      <td>Hermann Hesse</td>
      <td>Adventure stories</td>
      <td>http://books.google.com/books/content?id=rq6JP...</td>
      <td>This book tells the tale of a man who goes on ...</td>
      <td>2002.0</td>
      <td>3.70</td>
      <td>175.0</td>
      <td>24.0</td>
      <td>0</td>
      <td>23.0</td>
    </tr>
    <tr>
      <th>6804</th>
      <td>9788179921623</td>
      <td>817992162X</td>
      <td>The Monk Who Sold His Ferrari: A Fable About F...</td>
      <td>NaN</td>
      <td>Robin Sharma</td>
      <td>Health &amp; Fitness</td>
      <td>http://books.google.com/books/content?id=c_7mf...</td>
      <td>Wisdom to Create a Life of Passion, Purpose, a...</td>
      <td>2003.0</td>
      <td>3.82</td>
      <td>198.0</td>
      <td>1568.0</td>
      <td>0</td>
      <td>22.0</td>
    </tr>
    <tr>
      <th>6805</th>
      <td>9788185300535</td>
      <td>8185300534</td>
      <td>I Am that</td>
      <td>Talks with Sri Nisargadatta Maharaj</td>
      <td>Sri Nisargadatta Maharaj;Sudhakar S. Dikshit</td>
      <td>Philosophy</td>
      <td>http://books.google.com/books/content?id=Fv_JP...</td>
      <td>This collection of the timeless teachings of o...</td>
      <td>1999.0</td>
      <td>4.51</td>
      <td>531.0</td>
      <td>104.0</td>
      <td>0</td>
      <td>26.0</td>
    </tr>
    <tr>
      <th>6808</th>
      <td>9789027712059</td>
      <td>9027712050</td>
      <td>The Berlin Phenomenology</td>
      <td>NaN</td>
      <td>Georg Wilhelm Friedrich Hegel</td>
      <td>History</td>
      <td>http://books.google.com/books/content?id=Vy7Sk...</td>
      <td>Since the three volume edition ofHegel's Philo...</td>
      <td>1981.0</td>
      <td>0.00</td>
      <td>210.0</td>
      <td>0.0</td>
      <td>0</td>
      <td>44.0</td>
    </tr>
    <tr>
      <th>6809</th>
      <td>9789042003408</td>
      <td>9042003405</td>
      <td>'I'm Telling You Stories'</td>
      <td>Jeanette Winterson and the Politics of Reading</td>
      <td>Helena Grice;Tim Woods</td>
      <td>Literary Criticism</td>
      <td>http://books.google.com/books/content?id=2lVyR...</td>
      <td>This is a jubilant and rewarding collection of...</td>
      <td>1998.0</td>
      <td>3.70</td>
      <td>136.0</td>
      <td>10.0</td>
      <td>0</td>
      <td>27.0</td>
    </tr>
  </tbody>
</table>
<p>6507 rows × 14 columns</p>
</div>




```python
book_missing["words_in_description"]=book_missing["description"].str.split().str.len()
```

    C:\Users\KIIT\AppData\Local\Temp\ipykernel_27768\2610352667.py:1: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      book_missing["words_in_description"]=book_missing["description"].str.split().str.len()
    


```python
book_missing
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>isbn13</th>
      <th>isbn10</th>
      <th>title</th>
      <th>subtitle</th>
      <th>authors</th>
      <th>categories</th>
      <th>thumbnail</th>
      <th>description</th>
      <th>published_year</th>
      <th>average_rating</th>
      <th>num_pages</th>
      <th>ratings_count</th>
      <th>missing_description</th>
      <th>age_of_books</th>
      <th>words_in_description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>9780002005883</td>
      <td>0002005883</td>
      <td>Gilead</td>
      <td>NaN</td>
      <td>Marilynne Robinson</td>
      <td>Fiction</td>
      <td>http://books.google.com/books/content?id=KQZCP...</td>
      <td>A NOVEL THAT READERS and critics have been eag...</td>
      <td>2004.0</td>
      <td>3.85</td>
      <td>247.0</td>
      <td>361.0</td>
      <td>0</td>
      <td>21.0</td>
      <td>199</td>
    </tr>
    <tr>
      <th>1</th>
      <td>9780002261982</td>
      <td>0002261987</td>
      <td>Spider's Web</td>
      <td>A Novel</td>
      <td>Charles Osborne;Agatha Christie</td>
      <td>Detective and mystery stories</td>
      <td>http://books.google.com/books/content?id=gA5GP...</td>
      <td>A new 'Christie for Christmas' -- a full-lengt...</td>
      <td>2000.0</td>
      <td>3.83</td>
      <td>241.0</td>
      <td>5164.0</td>
      <td>0</td>
      <td>25.0</td>
      <td>205</td>
    </tr>
    <tr>
      <th>2</th>
      <td>9780006163831</td>
      <td>0006163831</td>
      <td>The One Tree</td>
      <td>NaN</td>
      <td>Stephen R. Donaldson</td>
      <td>American fiction</td>
      <td>http://books.google.com/books/content?id=OmQaw...</td>
      <td>Volume Two of Stephen Donaldson's acclaimed se...</td>
      <td>1982.0</td>
      <td>3.97</td>
      <td>479.0</td>
      <td>172.0</td>
      <td>0</td>
      <td>43.0</td>
      <td>14</td>
    </tr>
    <tr>
      <th>3</th>
      <td>9780006178736</td>
      <td>0006178731</td>
      <td>Rage of angels</td>
      <td>NaN</td>
      <td>Sidney Sheldon</td>
      <td>Fiction</td>
      <td>http://books.google.com/books/content?id=FKo2T...</td>
      <td>A memorable, mesmerizing heroine Jennifer -- b...</td>
      <td>1993.0</td>
      <td>3.93</td>
      <td>512.0</td>
      <td>29532.0</td>
      <td>0</td>
      <td>32.0</td>
      <td>57</td>
    </tr>
    <tr>
      <th>4</th>
      <td>9780006280897</td>
      <td>0006280897</td>
      <td>The Four Loves</td>
      <td>NaN</td>
      <td>Clive Staples Lewis</td>
      <td>Christian life</td>
      <td>http://books.google.com/books/content?id=XhQ5X...</td>
      <td>Lewis' work on the nature of love divides love...</td>
      <td>2002.0</td>
      <td>4.15</td>
      <td>170.0</td>
      <td>33684.0</td>
      <td>0</td>
      <td>23.0</td>
      <td>45</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>6803</th>
      <td>9788173031014</td>
      <td>8173031010</td>
      <td>Journey to the East</td>
      <td>NaN</td>
      <td>Hermann Hesse</td>
      <td>Adventure stories</td>
      <td>http://books.google.com/books/content?id=rq6JP...</td>
      <td>This book tells the tale of a man who goes on ...</td>
      <td>2002.0</td>
      <td>3.70</td>
      <td>175.0</td>
      <td>24.0</td>
      <td>0</td>
      <td>23.0</td>
      <td>63</td>
    </tr>
    <tr>
      <th>6804</th>
      <td>9788179921623</td>
      <td>817992162X</td>
      <td>The Monk Who Sold His Ferrari: A Fable About F...</td>
      <td>NaN</td>
      <td>Robin Sharma</td>
      <td>Health &amp; Fitness</td>
      <td>http://books.google.com/books/content?id=c_7mf...</td>
      <td>Wisdom to Create a Life of Passion, Purpose, a...</td>
      <td>2003.0</td>
      <td>3.82</td>
      <td>198.0</td>
      <td>1568.0</td>
      <td>0</td>
      <td>22.0</td>
      <td>117</td>
    </tr>
    <tr>
      <th>6805</th>
      <td>9788185300535</td>
      <td>8185300534</td>
      <td>I Am that</td>
      <td>Talks with Sri Nisargadatta Maharaj</td>
      <td>Sri Nisargadatta Maharaj;Sudhakar S. Dikshit</td>
      <td>Philosophy</td>
      <td>http://books.google.com/books/content?id=Fv_JP...</td>
      <td>This collection of the timeless teachings of o...</td>
      <td>1999.0</td>
      <td>4.51</td>
      <td>531.0</td>
      <td>104.0</td>
      <td>0</td>
      <td>26.0</td>
      <td>174</td>
    </tr>
    <tr>
      <th>6808</th>
      <td>9789027712059</td>
      <td>9027712050</td>
      <td>The Berlin Phenomenology</td>
      <td>NaN</td>
      <td>Georg Wilhelm Friedrich Hegel</td>
      <td>History</td>
      <td>http://books.google.com/books/content?id=Vy7Sk...</td>
      <td>Since the three volume edition ofHegel's Philo...</td>
      <td>1981.0</td>
      <td>0.00</td>
      <td>210.0</td>
      <td>0.0</td>
      <td>0</td>
      <td>44.0</td>
      <td>245</td>
    </tr>
    <tr>
      <th>6809</th>
      <td>9789042003408</td>
      <td>9042003405</td>
      <td>'I'm Telling You Stories'</td>
      <td>Jeanette Winterson and the Politics of Reading</td>
      <td>Helena Grice;Tim Woods</td>
      <td>Literary Criticism</td>
      <td>http://books.google.com/books/content?id=2lVyR...</td>
      <td>This is a jubilant and rewarding collection of...</td>
      <td>1998.0</td>
      <td>3.70</td>
      <td>136.0</td>
      <td>10.0</td>
      <td>0</td>
      <td>27.0</td>
      <td>20</td>
    </tr>
  </tbody>
</table>
<p>6507 rows × 15 columns</p>
</div>




```python
book_missing.loc[book_missing["words_in_description"].between(1,4),"description"]
```




    6                                           Donation.
    11                                     Fantasy-roman.
    748              Includes bibliographical references.
    770                             Bound For Oregon (PB)
    775                                No Marketing Blurb
    812                                No Marketing Blurb
    857                          First published in 1813.
    944                         Edited by Maurice Hindle.
    953                        DEFOE/ROBINSON CRUSOE (BC)
    954                             Edited by John Carey.
    962                         ALLEN/GETTING THINGS DONE
    1054                            GILBERT/EAT PRAY LOVE
    1056    "Graham Greene centennial, 1904-2004"--Cover.
    1060                   STEINBECK/GRAPES OF WRATH (BC)
    1346                                   Fantasy-roman.
    1546                                      Winter 2003
    1610                                      Winter 1999
    1813                             National bestseller.
    1981                                         Romance.
    2089                               Oprah's Book Club.
    2372                       KANDEL/IN SEARCH OF MEMORY
    2946                           FICTION-ROMANCE/GOTHIC
    3064                               No Marketing Blurb
    3364                                   Fantasy-roman.
    3425                               A novel of Israel.
    3435                                 Science fiction.
    3611                                Cast ages: adult.
    3641                           A Classic Robot novel.
    3645                           Science fiction-roman.
    3857         Comprehensive Teacher's Guide available.
    3959                                   Ketubot Part I
    4262                             Issued in container.
    4898                                   Fantasy roman.
    5015                                             See:
    5090                                                ?
    5135                              (Autobiographical).
    5161                          A classic rediscovered.
    5243                                                .
    5245                                                .
    5332                               No Marketing Blurb
    5493                         Motion, Sound, and Heat.
    5505                                    Eventyrroman.
    5599                                             #48.
    5652                 see www.BloodMoonProductions.com
    6066                               No Marketing Blurb
    6144                             Dominion 3rd Edition
    6180                                  Revised edition
    6368                                        undefined
    6402                           Meaning of life novel.
    6499                                           Roman.
    6557                                 Kriminalromaner.
    6571                   Translated by Anthony Burgess.
    6695                               No Marketing Blurb
    6721                                          Horror.
    6794                             源氏物語54帖、「宮田切り絵」の真骨頂。
    Name: description, dtype: object




```python
book_missing.loc[book_missing["words_in_description"].between(5,14),"description"]
```




    2       Volume Two of Stephen Donaldson's acclaimed se...
    38      Koko is Peter Straub's foray into the psycholo...
    70      A matter of life and death - and the Throne of...
    77                         Nonsense rhyming story. 4 yrs+
    84      A study guide for the novel There's a Boy in t...
                                  ...                        
    6715    The first comprehensive guide to addressing Na...
    6726       Presents two complete novels from Henry James.
    6757                          Audio Book- unabriged on CD
    6776    Raymond Chandler meets The Exorcist. Classic n...
    6795    Book Of Five Rings is a Kodansha International...
    Name: description, Length: 308, dtype: object




```python
book_missing.loc[book_missing["words_in_description"].between(15,24),"description"]
```




    10      One of Sidney Sheldon's most popular and bests...
    32      Tells the story of three generations of Chines...
    36      A magical and fantastic collection of early st...
    57      A young drifter finds more than he bargained f...
    68      A new 'The Doors of Perception' for the 21st c...
                                  ...                        
    6767    Everything from the fingerprints of the gods t...
    6782    Displays one of America's leading physicist's ...
    6783    Basics Illustration 01: Thinking Visually expl...
    6789    Provides an introduction to the American artis...
    6809    This is a jubilant and rewarding collection of...
    Name: description, Length: 947, dtype: object




```python
 book_missing.loc[book_missing["words_in_description"].between(25,34),"description"]
```




    9       Kate Blackwell is an enigma and one of the mos...
    14      Available in the U.S. for the first time, this...
    20      It is 1937, and Charles Ashworth, a Canon to t...
    21      Reissue of the author's most famous and well-l...
    46      No one believes a little girl when she insists...
                                  ...                        
    6760    Joel, an English teacher, has never really lik...
    6766    Discusses the historical and intellectual back...
    6775    Presents nearly one thousand recipes--from app...
    6779    Edited by the creator and executive producer o...
    6799    This book is the story of a young girl obsesse...
    Name: description, Length: 1229, dtype: object




```python
books_missing_25_words=book_missing[book_missing["words_in_description"]>=25]
books_missing_25_words
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>isbn13</th>
      <th>isbn10</th>
      <th>title</th>
      <th>subtitle</th>
      <th>authors</th>
      <th>categories</th>
      <th>thumbnail</th>
      <th>description</th>
      <th>published_year</th>
      <th>average_rating</th>
      <th>num_pages</th>
      <th>ratings_count</th>
      <th>missing_description</th>
      <th>age_of_books</th>
      <th>words_in_description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>9780002005883</td>
      <td>0002005883</td>
      <td>Gilead</td>
      <td>NaN</td>
      <td>Marilynne Robinson</td>
      <td>Fiction</td>
      <td>http://books.google.com/books/content?id=KQZCP...</td>
      <td>A NOVEL THAT READERS and critics have been eag...</td>
      <td>2004.0</td>
      <td>3.85</td>
      <td>247.0</td>
      <td>361.0</td>
      <td>0</td>
      <td>21.0</td>
      <td>199</td>
    </tr>
    <tr>
      <th>1</th>
      <td>9780002261982</td>
      <td>0002261987</td>
      <td>Spider's Web</td>
      <td>A Novel</td>
      <td>Charles Osborne;Agatha Christie</td>
      <td>Detective and mystery stories</td>
      <td>http://books.google.com/books/content?id=gA5GP...</td>
      <td>A new 'Christie for Christmas' -- a full-lengt...</td>
      <td>2000.0</td>
      <td>3.83</td>
      <td>241.0</td>
      <td>5164.0</td>
      <td>0</td>
      <td>25.0</td>
      <td>205</td>
    </tr>
    <tr>
      <th>3</th>
      <td>9780006178736</td>
      <td>0006178731</td>
      <td>Rage of angels</td>
      <td>NaN</td>
      <td>Sidney Sheldon</td>
      <td>Fiction</td>
      <td>http://books.google.com/books/content?id=FKo2T...</td>
      <td>A memorable, mesmerizing heroine Jennifer -- b...</td>
      <td>1993.0</td>
      <td>3.93</td>
      <td>512.0</td>
      <td>29532.0</td>
      <td>0</td>
      <td>32.0</td>
      <td>57</td>
    </tr>
    <tr>
      <th>4</th>
      <td>9780006280897</td>
      <td>0006280897</td>
      <td>The Four Loves</td>
      <td>NaN</td>
      <td>Clive Staples Lewis</td>
      <td>Christian life</td>
      <td>http://books.google.com/books/content?id=XhQ5X...</td>
      <td>Lewis' work on the nature of love divides love...</td>
      <td>2002.0</td>
      <td>4.15</td>
      <td>170.0</td>
      <td>33684.0</td>
      <td>0</td>
      <td>23.0</td>
      <td>45</td>
    </tr>
    <tr>
      <th>5</th>
      <td>9780006280934</td>
      <td>0006280935</td>
      <td>The Problem of Pain</td>
      <td>NaN</td>
      <td>Clive Staples Lewis</td>
      <td>Christian life</td>
      <td>http://books.google.com/books/content?id=Kk-uV...</td>
      <td>"In The Problem of Pain, C.S. Lewis, one of th...</td>
      <td>2002.0</td>
      <td>4.09</td>
      <td>176.0</td>
      <td>37569.0</td>
      <td>0</td>
      <td>23.0</td>
      <td>75</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>6802</th>
      <td>9788172235222</td>
      <td>8172235224</td>
      <td>Mistaken Identity</td>
      <td>NaN</td>
      <td>Nayantara Sahgal</td>
      <td>Indic fiction (English)</td>
      <td>http://books.google.com/books/content?id=q-tKP...</td>
      <td>On A Train Journey Home To North India After L...</td>
      <td>2003.0</td>
      <td>2.93</td>
      <td>324.0</td>
      <td>0.0</td>
      <td>0</td>
      <td>22.0</td>
      <td>288</td>
    </tr>
    <tr>
      <th>6803</th>
      <td>9788173031014</td>
      <td>8173031010</td>
      <td>Journey to the East</td>
      <td>NaN</td>
      <td>Hermann Hesse</td>
      <td>Adventure stories</td>
      <td>http://books.google.com/books/content?id=rq6JP...</td>
      <td>This book tells the tale of a man who goes on ...</td>
      <td>2002.0</td>
      <td>3.70</td>
      <td>175.0</td>
      <td>24.0</td>
      <td>0</td>
      <td>23.0</td>
      <td>63</td>
    </tr>
    <tr>
      <th>6804</th>
      <td>9788179921623</td>
      <td>817992162X</td>
      <td>The Monk Who Sold His Ferrari: A Fable About F...</td>
      <td>NaN</td>
      <td>Robin Sharma</td>
      <td>Health &amp; Fitness</td>
      <td>http://books.google.com/books/content?id=c_7mf...</td>
      <td>Wisdom to Create a Life of Passion, Purpose, a...</td>
      <td>2003.0</td>
      <td>3.82</td>
      <td>198.0</td>
      <td>1568.0</td>
      <td>0</td>
      <td>22.0</td>
      <td>117</td>
    </tr>
    <tr>
      <th>6805</th>
      <td>9788185300535</td>
      <td>8185300534</td>
      <td>I Am that</td>
      <td>Talks with Sri Nisargadatta Maharaj</td>
      <td>Sri Nisargadatta Maharaj;Sudhakar S. Dikshit</td>
      <td>Philosophy</td>
      <td>http://books.google.com/books/content?id=Fv_JP...</td>
      <td>This collection of the timeless teachings of o...</td>
      <td>1999.0</td>
      <td>4.51</td>
      <td>531.0</td>
      <td>104.0</td>
      <td>0</td>
      <td>26.0</td>
      <td>174</td>
    </tr>
    <tr>
      <th>6808</th>
      <td>9789027712059</td>
      <td>9027712050</td>
      <td>The Berlin Phenomenology</td>
      <td>NaN</td>
      <td>Georg Wilhelm Friedrich Hegel</td>
      <td>History</td>
      <td>http://books.google.com/books/content?id=Vy7Sk...</td>
      <td>Since the three volume edition ofHegel's Philo...</td>
      <td>1981.0</td>
      <td>0.00</td>
      <td>210.0</td>
      <td>0.0</td>
      <td>0</td>
      <td>44.0</td>
      <td>245</td>
    </tr>
  </tbody>
</table>
<p>5197 rows × 15 columns</p>
</div>




```python
books_missing_25_words["title_and_subtitles"]=(
    np.where(books_missing_25_words["subtitle"].isna(), books_missing_25_words["title"],
             books_missing_25_words[["title","subtitle"]].astype(str).agg(": ".join, axis=1))
)
```

    C:\Users\KIIT\AppData\Local\Temp\ipykernel_27768\1587758821.py:1: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      books_missing_25_words["title_and_subtitles"]=(
    


```python
books_missing_25_words
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>isbn13</th>
      <th>isbn10</th>
      <th>title</th>
      <th>subtitle</th>
      <th>authors</th>
      <th>categories</th>
      <th>thumbnail</th>
      <th>description</th>
      <th>published_year</th>
      <th>average_rating</th>
      <th>num_pages</th>
      <th>ratings_count</th>
      <th>missing_description</th>
      <th>age_of_books</th>
      <th>words_in_description</th>
      <th>title_and_subtitles</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>9780002005883</td>
      <td>0002005883</td>
      <td>Gilead</td>
      <td>NaN</td>
      <td>Marilynne Robinson</td>
      <td>Fiction</td>
      <td>http://books.google.com/books/content?id=KQZCP...</td>
      <td>A NOVEL THAT READERS and critics have been eag...</td>
      <td>2004.0</td>
      <td>3.85</td>
      <td>247.0</td>
      <td>361.0</td>
      <td>0</td>
      <td>21.0</td>
      <td>199</td>
      <td>Gilead</td>
    </tr>
    <tr>
      <th>1</th>
      <td>9780002261982</td>
      <td>0002261987</td>
      <td>Spider's Web</td>
      <td>A Novel</td>
      <td>Charles Osborne;Agatha Christie</td>
      <td>Detective and mystery stories</td>
      <td>http://books.google.com/books/content?id=gA5GP...</td>
      <td>A new 'Christie for Christmas' -- a full-lengt...</td>
      <td>2000.0</td>
      <td>3.83</td>
      <td>241.0</td>
      <td>5164.0</td>
      <td>0</td>
      <td>25.0</td>
      <td>205</td>
      <td>Spider's Web: A Novel</td>
    </tr>
    <tr>
      <th>3</th>
      <td>9780006178736</td>
      <td>0006178731</td>
      <td>Rage of angels</td>
      <td>NaN</td>
      <td>Sidney Sheldon</td>
      <td>Fiction</td>
      <td>http://books.google.com/books/content?id=FKo2T...</td>
      <td>A memorable, mesmerizing heroine Jennifer -- b...</td>
      <td>1993.0</td>
      <td>3.93</td>
      <td>512.0</td>
      <td>29532.0</td>
      <td>0</td>
      <td>32.0</td>
      <td>57</td>
      <td>Rage of angels</td>
    </tr>
    <tr>
      <th>4</th>
      <td>9780006280897</td>
      <td>0006280897</td>
      <td>The Four Loves</td>
      <td>NaN</td>
      <td>Clive Staples Lewis</td>
      <td>Christian life</td>
      <td>http://books.google.com/books/content?id=XhQ5X...</td>
      <td>Lewis' work on the nature of love divides love...</td>
      <td>2002.0</td>
      <td>4.15</td>
      <td>170.0</td>
      <td>33684.0</td>
      <td>0</td>
      <td>23.0</td>
      <td>45</td>
      <td>The Four Loves</td>
    </tr>
    <tr>
      <th>5</th>
      <td>9780006280934</td>
      <td>0006280935</td>
      <td>The Problem of Pain</td>
      <td>NaN</td>
      <td>Clive Staples Lewis</td>
      <td>Christian life</td>
      <td>http://books.google.com/books/content?id=Kk-uV...</td>
      <td>"In The Problem of Pain, C.S. Lewis, one of th...</td>
      <td>2002.0</td>
      <td>4.09</td>
      <td>176.0</td>
      <td>37569.0</td>
      <td>0</td>
      <td>23.0</td>
      <td>75</td>
      <td>The Problem of Pain</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>6802</th>
      <td>9788172235222</td>
      <td>8172235224</td>
      <td>Mistaken Identity</td>
      <td>NaN</td>
      <td>Nayantara Sahgal</td>
      <td>Indic fiction (English)</td>
      <td>http://books.google.com/books/content?id=q-tKP...</td>
      <td>On A Train Journey Home To North India After L...</td>
      <td>2003.0</td>
      <td>2.93</td>
      <td>324.0</td>
      <td>0.0</td>
      <td>0</td>
      <td>22.0</td>
      <td>288</td>
      <td>Mistaken Identity</td>
    </tr>
    <tr>
      <th>6803</th>
      <td>9788173031014</td>
      <td>8173031010</td>
      <td>Journey to the East</td>
      <td>NaN</td>
      <td>Hermann Hesse</td>
      <td>Adventure stories</td>
      <td>http://books.google.com/books/content?id=rq6JP...</td>
      <td>This book tells the tale of a man who goes on ...</td>
      <td>2002.0</td>
      <td>3.70</td>
      <td>175.0</td>
      <td>24.0</td>
      <td>0</td>
      <td>23.0</td>
      <td>63</td>
      <td>Journey to the East</td>
    </tr>
    <tr>
      <th>6804</th>
      <td>9788179921623</td>
      <td>817992162X</td>
      <td>The Monk Who Sold His Ferrari: A Fable About F...</td>
      <td>NaN</td>
      <td>Robin Sharma</td>
      <td>Health &amp; Fitness</td>
      <td>http://books.google.com/books/content?id=c_7mf...</td>
      <td>Wisdom to Create a Life of Passion, Purpose, a...</td>
      <td>2003.0</td>
      <td>3.82</td>
      <td>198.0</td>
      <td>1568.0</td>
      <td>0</td>
      <td>22.0</td>
      <td>117</td>
      <td>The Monk Who Sold His Ferrari: A Fable About F...</td>
    </tr>
    <tr>
      <th>6805</th>
      <td>9788185300535</td>
      <td>8185300534</td>
      <td>I Am that</td>
      <td>Talks with Sri Nisargadatta Maharaj</td>
      <td>Sri Nisargadatta Maharaj;Sudhakar S. Dikshit</td>
      <td>Philosophy</td>
      <td>http://books.google.com/books/content?id=Fv_JP...</td>
      <td>This collection of the timeless teachings of o...</td>
      <td>1999.0</td>
      <td>4.51</td>
      <td>531.0</td>
      <td>104.0</td>
      <td>0</td>
      <td>26.0</td>
      <td>174</td>
      <td>I Am that: Talks with Sri Nisargadatta Maharaj</td>
    </tr>
    <tr>
      <th>6808</th>
      <td>9789027712059</td>
      <td>9027712050</td>
      <td>The Berlin Phenomenology</td>
      <td>NaN</td>
      <td>Georg Wilhelm Friedrich Hegel</td>
      <td>History</td>
      <td>http://books.google.com/books/content?id=Vy7Sk...</td>
      <td>Since the three volume edition ofHegel's Philo...</td>
      <td>1981.0</td>
      <td>0.00</td>
      <td>210.0</td>
      <td>0.0</td>
      <td>0</td>
      <td>44.0</td>
      <td>245</td>
      <td>The Berlin Phenomenology</td>
    </tr>
  </tbody>
</table>
<p>5197 rows × 16 columns</p>
</div>




```python
books_missing_25_words["tagged_description"]=books_missing_25_words[["isbn13","description"]].astype(str).agg(": ".join, axis=1)
```

    C:\Users\KIIT\AppData\Local\Temp\ipykernel_27768\3892403912.py:1: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      books_missing_25_words["tagged_description"]=books_missing_25_words[["isbn13","description"]].astype(str).agg(": ".join, axis=1)
    


```python
books_missing_25_words
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>isbn13</th>
      <th>isbn10</th>
      <th>title</th>
      <th>subtitle</th>
      <th>authors</th>
      <th>categories</th>
      <th>thumbnail</th>
      <th>description</th>
      <th>published_year</th>
      <th>average_rating</th>
      <th>num_pages</th>
      <th>ratings_count</th>
      <th>missing_description</th>
      <th>age_of_books</th>
      <th>words_in_description</th>
      <th>title_and_subtitles</th>
      <th>tagged_description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>9780002005883</td>
      <td>0002005883</td>
      <td>Gilead</td>
      <td>NaN</td>
      <td>Marilynne Robinson</td>
      <td>Fiction</td>
      <td>http://books.google.com/books/content?id=KQZCP...</td>
      <td>A NOVEL THAT READERS and critics have been eag...</td>
      <td>2004.0</td>
      <td>3.85</td>
      <td>247.0</td>
      <td>361.0</td>
      <td>0</td>
      <td>21.0</td>
      <td>199</td>
      <td>Gilead</td>
      <td>9780002005883: A NOVEL THAT READERS and critic...</td>
    </tr>
    <tr>
      <th>1</th>
      <td>9780002261982</td>
      <td>0002261987</td>
      <td>Spider's Web</td>
      <td>A Novel</td>
      <td>Charles Osborne;Agatha Christie</td>
      <td>Detective and mystery stories</td>
      <td>http://books.google.com/books/content?id=gA5GP...</td>
      <td>A new 'Christie for Christmas' -- a full-lengt...</td>
      <td>2000.0</td>
      <td>3.83</td>
      <td>241.0</td>
      <td>5164.0</td>
      <td>0</td>
      <td>25.0</td>
      <td>205</td>
      <td>Spider's Web: A Novel</td>
      <td>9780002261982: A new 'Christie for Christmas' ...</td>
    </tr>
    <tr>
      <th>3</th>
      <td>9780006178736</td>
      <td>0006178731</td>
      <td>Rage of angels</td>
      <td>NaN</td>
      <td>Sidney Sheldon</td>
      <td>Fiction</td>
      <td>http://books.google.com/books/content?id=FKo2T...</td>
      <td>A memorable, mesmerizing heroine Jennifer -- b...</td>
      <td>1993.0</td>
      <td>3.93</td>
      <td>512.0</td>
      <td>29532.0</td>
      <td>0</td>
      <td>32.0</td>
      <td>57</td>
      <td>Rage of angels</td>
      <td>9780006178736: A memorable, mesmerizing heroin...</td>
    </tr>
    <tr>
      <th>4</th>
      <td>9780006280897</td>
      <td>0006280897</td>
      <td>The Four Loves</td>
      <td>NaN</td>
      <td>Clive Staples Lewis</td>
      <td>Christian life</td>
      <td>http://books.google.com/books/content?id=XhQ5X...</td>
      <td>Lewis' work on the nature of love divides love...</td>
      <td>2002.0</td>
      <td>4.15</td>
      <td>170.0</td>
      <td>33684.0</td>
      <td>0</td>
      <td>23.0</td>
      <td>45</td>
      <td>The Four Loves</td>
      <td>9780006280897: Lewis' work on the nature of lo...</td>
    </tr>
    <tr>
      <th>5</th>
      <td>9780006280934</td>
      <td>0006280935</td>
      <td>The Problem of Pain</td>
      <td>NaN</td>
      <td>Clive Staples Lewis</td>
      <td>Christian life</td>
      <td>http://books.google.com/books/content?id=Kk-uV...</td>
      <td>"In The Problem of Pain, C.S. Lewis, one of th...</td>
      <td>2002.0</td>
      <td>4.09</td>
      <td>176.0</td>
      <td>37569.0</td>
      <td>0</td>
      <td>23.0</td>
      <td>75</td>
      <td>The Problem of Pain</td>
      <td>9780006280934: "In The Problem of Pain, C.S. L...</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>6802</th>
      <td>9788172235222</td>
      <td>8172235224</td>
      <td>Mistaken Identity</td>
      <td>NaN</td>
      <td>Nayantara Sahgal</td>
      <td>Indic fiction (English)</td>
      <td>http://books.google.com/books/content?id=q-tKP...</td>
      <td>On A Train Journey Home To North India After L...</td>
      <td>2003.0</td>
      <td>2.93</td>
      <td>324.0</td>
      <td>0.0</td>
      <td>0</td>
      <td>22.0</td>
      <td>288</td>
      <td>Mistaken Identity</td>
      <td>9788172235222: On A Train Journey Home To Nort...</td>
    </tr>
    <tr>
      <th>6803</th>
      <td>9788173031014</td>
      <td>8173031010</td>
      <td>Journey to the East</td>
      <td>NaN</td>
      <td>Hermann Hesse</td>
      <td>Adventure stories</td>
      <td>http://books.google.com/books/content?id=rq6JP...</td>
      <td>This book tells the tale of a man who goes on ...</td>
      <td>2002.0</td>
      <td>3.70</td>
      <td>175.0</td>
      <td>24.0</td>
      <td>0</td>
      <td>23.0</td>
      <td>63</td>
      <td>Journey to the East</td>
      <td>9788173031014: This book tells the tale of a m...</td>
    </tr>
    <tr>
      <th>6804</th>
      <td>9788179921623</td>
      <td>817992162X</td>
      <td>The Monk Who Sold His Ferrari: A Fable About F...</td>
      <td>NaN</td>
      <td>Robin Sharma</td>
      <td>Health &amp; Fitness</td>
      <td>http://books.google.com/books/content?id=c_7mf...</td>
      <td>Wisdom to Create a Life of Passion, Purpose, a...</td>
      <td>2003.0</td>
      <td>3.82</td>
      <td>198.0</td>
      <td>1568.0</td>
      <td>0</td>
      <td>22.0</td>
      <td>117</td>
      <td>The Monk Who Sold His Ferrari: A Fable About F...</td>
      <td>9788179921623: Wisdom to Create a Life of Pass...</td>
    </tr>
    <tr>
      <th>6805</th>
      <td>9788185300535</td>
      <td>8185300534</td>
      <td>I Am that</td>
      <td>Talks with Sri Nisargadatta Maharaj</td>
      <td>Sri Nisargadatta Maharaj;Sudhakar S. Dikshit</td>
      <td>Philosophy</td>
      <td>http://books.google.com/books/content?id=Fv_JP...</td>
      <td>This collection of the timeless teachings of o...</td>
      <td>1999.0</td>
      <td>4.51</td>
      <td>531.0</td>
      <td>104.0</td>
      <td>0</td>
      <td>26.0</td>
      <td>174</td>
      <td>I Am that: Talks with Sri Nisargadatta Maharaj</td>
      <td>9788185300535: This collection of the timeless...</td>
    </tr>
    <tr>
      <th>6808</th>
      <td>9789027712059</td>
      <td>9027712050</td>
      <td>The Berlin Phenomenology</td>
      <td>NaN</td>
      <td>Georg Wilhelm Friedrich Hegel</td>
      <td>History</td>
      <td>http://books.google.com/books/content?id=Vy7Sk...</td>
      <td>Since the three volume edition ofHegel's Philo...</td>
      <td>1981.0</td>
      <td>0.00</td>
      <td>210.0</td>
      <td>0.0</td>
      <td>0</td>
      <td>44.0</td>
      <td>245</td>
      <td>The Berlin Phenomenology</td>
      <td>9789027712059: Since the three volume edition ...</td>
    </tr>
  </tbody>
</table>
<p>5197 rows × 17 columns</p>
</div>




```python
(
    books_missing_25_words
    .drop(["subtitle","missing_description","age_of_books","words_in_description"], axis=1)
    .to_csv("books_cleaned.csv", index=False)
)
```
