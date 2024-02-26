Welcome to the PDFtoTXT wiki!

## What is PDFtoTXT?

PDFtoTXT is a simple Python library that can be used to extract text from scanned PDF documents. It is built on top of the PyMuPDF and PyTesseract libraries and is designed to be easy to integrate into your existing projects.

## How does it work?

PDFtoTXT works by first extracting the full page images from the PDF document using PyMuPDF. It then uses PyTesseract to extract the text from each image. The extracted text is then combined into a single string and returned to the caller.

## How do I use it?

To use PDFtoTXT, you first need to install the PyMuPDF and PyTesseract libraries. You can then import the PDFtoTXT module and call the extract_text function, passing in the path to the PDF file you want to extract text from.