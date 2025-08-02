 PDF Tools App

## Overview

The **PDF Tools App** is a desktop application built using **Python**, **Tkinter**, and **PyPDF2** that allows users to merge and split PDF files easily. It provides a clean and modern UI with dark theme support, where users can select, manage, and modify PDF files.

### Key Features
- **Merge PDFs**: Combine multiple PDF files into one.
- **Split PDF**: Split a PDF into smaller files based on a given page range.
- **Modern UI**: A clean, user-friendly interface powered by `customtkinter` with a dark theme.
- **File Management**: Users can add, clear, and select files through the application interface.

## Requirements

- Python 3.x
- `customtkinter` library (for UI)
- `PyPDF2` library (for PDF operations)

### Installation

To get started with the app, follow these steps:

1. **Navigate to the project directory**.
2. **Install the required dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

    The `requirements.txt` should contain the following libraries:
    ```
    customtkinter
    PyPDF2
    ```

3. **Run the application**:
    ```bash
    python app.py
    ```

## Usage

### Merging PDFs

1. Open the app.
2. Navigate to the **"Merge PDFs"** tab.
3. Click on the **"Add Files"** button to select PDF files you want to merge.
4. Click **"Merge PDFs"** after selecting at least two files.
5. Choose where to save the merged file.

### Splitting PDFs

1. Open the app.
2. Navigate to the **"Split PDF"** tab.
3. Select the PDF file to split using **"Select PDF"**.
4. Enter the page range (e.g., `1-5,7-10`).
5. Click **"Split PDF"** to split the selected PDF based on the range.
6. Choose a directory to save the split files.

## Screenshots

![Main Screen](screenshots/main_screen.png)

![Merge PDFs](screenshots/merge_pdfs.png)

![Split PDF](screenshots/split_pdf.png)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- **customtkinter**: For providing the modern UI components.
- **PyPDF2**: For handling PDF merging and splitting operations.
- **Python**: The programming language used for this project.
