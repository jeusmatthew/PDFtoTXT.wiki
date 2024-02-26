## What is PDFtoTXT?

PDFtoTXT is a simple Python library that can be used to extract text from scanned PDF documents. It is built on top of the PyMuPDF and PyTesseract libraries and is designed to be easy to integrate into your existing projects.

## How does it work?

PDFtoTXT works by first extracting the full page images from the PDF document using PyMuPDF. It then uses PyTesseract to extract the text from each image. The extracted text is then combined into a single string and returned to the caller.

## How do I use it?

To use PDFtoTXT, you first need to install the PyMuPDF and PyTesseract libraries. You can then import the PDFtoTXT module and call the extract_text function, passing in the path to the PDF file you want to extract text from.

## Functional Requirements

1. The system will be able to analyze scanned documents in non-empty PDF format.
1. The system will return an error message if the given PDF does not contain images to scan
1. The system will be able to extract text from the scanned images in the PDF.
1. The system will be able to return the extracted text as a string.
1. Filters will be applied to each image extracted from the PDF to improve the OCR process.

## Non-Functional Requirements

1. The system will be able to process a PDF with up to 100 pages in less than 5 minutes.

### Constraints

1. The system will only work with scanned documents in PDF format.
1. The system will only work with documents that contain images to scan.
