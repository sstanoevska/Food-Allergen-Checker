The system receives an image of a food product label.
The image is enhanced using two techniques (CLAHE + sharpening and adaptive thresholding).
The system automatically selects the version that produces better OCR quality.
EasyOCR extracts text from the processed image (supports English and Bulgarian).
The raw OCR text is cleaned to remove noise and correct common OCR mistakes (for example fixing merged words or misread characters).
The system searches for allergen keywords (e.g., milk, gluten, nuts) and warning phrases (“may contain”, “traces of”).
Based on this, it classifies the product as: SAFE, WARNING and UNSAFE.
If ambiguous phrases appear (e.g., “gluten-free”, “may contain traces”), a Hugging Face NLP model analyzes the sentence context to determine: FREE_FROM, MAY_CONTAIN, CONTAINS, which reduces false positives.

The system returns a structured JSON response containing:
-Final classification
-Detected allergen terms
-Evidence text
-Method used (BASELINE or HF)

