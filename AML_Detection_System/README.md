Installation:
1. Install Python 3.9+.
2. Open VS Code and create a new folder.
3. Extract this ZIP file into the folder.
4. Open terminal in VS Code and run: pip install -r requirements.txt
5. Ensure dataset folder contains images (AML and Normal).
6. Run the project: python mySite.py

Running:
- Access http://127.0.0.1:5000/ in your browser.
- Login with: username=admin, password=1234.
- Navigate through pages.

Dataset:
- Contains 200 sample images (100 AML, 100 Normal in train; 10 AML, 10 Normal in test).
- For 1 million dataset, download from TCIA (https://www.cancerimagingarchive.net/) or Kaggle.

Note:
- Place your own images in dataset/train and dataset/test if needed.
- Models are dummy trained; train with full dataset for better accuracy.