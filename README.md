PDF Protection Tool
📘 Overview

The PDF Protection Tool is a Python-based project designed to help users secure their confidential PDF files using password encryption. It allows you to protect any PDF document, preventing unauthorized access and ensuring data privacy.

⚙️ Features

Encrypts existing PDF files with a user-defined password.

Uses the PyPDF2 library for reading and writing PDF files.

Validates input and handles common file-related errors.

Command-line based — easy to use and automate.

🧠 How It Works

The script reads an input PDF file using PdfReader.

Each page is added to a new PdfWriter object.

The new file is encrypted using the provided password.

The encrypted PDF is saved as a new file (e.g., protected_output.pdf).

🚀 Usage

Run the script from the terminal using:

python pdf_protection_tool.py <input_pdf> <output_pdf> <password>


Example:

python pdf_protection_tool.py report.pdf secure_report.pdf mysecret123

🧩 Requirements

Make sure you have the required package installed:

pip install PyPDF
