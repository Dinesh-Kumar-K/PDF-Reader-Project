```markdown
This notebook demonstrates how to extract text from a PDF file, process it, and create a DataFrame containing specific information.

## 1. Initial Setup

First, we define the URL of the PDF and import necessary libraries.

```python
url = "https://schoolofeminence.pseb.ac.in/public/frontpanel/docs/List-of-mapped-schools-SOE-School.pdf"
```

```python
import pandas as pd
import re
```

## 2. PDF Text Extraction Function

We define a function `extract_text_from_pdf` that uses the `PyMuPDF` library to open a PDF and extract text from each page.

```python
import fitz  # PyMuPDF

page_list = []
def extract_text_from_pdf(pdf_path):
    # Open the PDF file
    doc = fitz.open(pdf_path)

    # Initialize a variable to hold all extracted text
    extracted_text = ""

    # Loop through each page and extract text
    for page_num in range(doc.page_count):
        page = doc.load_page(page_num)
        extracted_text += page.get_text()

        page_list.append(page.get_text())

    # Close the PDF file
    doc.close()
    return extracted_text
```

## 3. Example Usage of Text Extraction

Here, we provide a sample PDF path and call the `extract_text_from_pdf` function to get the text.

```python
# Example usage
pdf_path = '/content/drive/MyDrive/Company Projects/PDF Reader Project/data/the-future-of-work-in-america-us-county-city-segments.pdf'  # Provide your PDF file path here
text = extract_text_from_pdf(pdf_path)
```

## 4. Data Processing and Filtering

The following code blocks perform various text processing steps:

*   Splitting the extracted text and specific page content into lines.
*   Filtering lines based on certain keywords or numeric patterns.
*   Identifying and collecting specific "segments" and their associated "locations".

```python
page_1_2 = '\n'.join(page_list[:2]).split('\n')
```

```python
list_text = text.split('\n')
```

```python
new_list_text =[]
```

```python
for inx,i in enumerate(list_text):
    if i in ['1', '2', '3', '4', '5', '6', '7', '8', '9', '10', '0', '11', '12']:
        print(i)
    elif any(key in i  for key in ['today and tomorrow', 'Institute']):
        print(i)
    else:
        new_list_text.append(i)
```

```python
for i in new_list_text:
  if 'tomorrow' in i:
      print(i)
```

```python
new_list_text[5:]
```

```python
allow_top = [
      'Rural Outliers', 'Distressed Americana',
   'Americana', 'Urban periphery', 'Trailing cities', 'America’s makers', 'Independent', 'Stable cities', 'College-centric towns','Silver cities',
   'Small powerhouses', 'High-growth hubs', 'Megacities'
  ]
```

```python
'Independent' in allow_top
```

```python
collect_df_text = []
for i in new_list_text[5:]:
    if i.strip() in allow_top:
        title = i
    collect_df_text.append((title,i))
    print((title,i))
```

## 5. DataFrame Creation and Export

Finally, we create a Pandas DataFrame from the collected data, assign column names, and save it to an Excel file.

```python
out_df = pd.DataFrame(collect_df_text)
```

```python
out_df.columns = ['Segment','Location']
```

```python
len(allow_top)
```

```python
out_df['Segment'].unique()
```

```python
out_df.to_excel('sample loactions details get from pdf.xlsx',index=False)
```

```python
df_output['Segment'].unique()
```

```python

```

```python
df_output
```
```