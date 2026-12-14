📄 Intelligent Document Processing (IDP) & Financial Audit Engine

A multimodal AI pipeline that extracts structured line-item data from raw invoice and receipt images and runs automated accounting, tax compliance, and approval policy guardrails before payment processing.

🚀 Key Features

• Multimodal Vision-to-JSON Extraction: Uses Google's gemini-3.5-flash-lite (with automatic retry & fallback to gemini-3.5-flash) and Pydantic schemas to extract vendor details, invoice numbers, dates, tax IDs, and line items directly from document images.
• Deterministic Financial & Compliance Guardrails:
	• Line-Item Verification: Validates that individual line items sum accurately to the stated subtotal.
	• Tax & Total Math Audit: Flags discrepancies between Subtotal + Tax and Stated Total to prevent vendor overcharges.
	• Tax Compliance Check: Verifies presence of a valid Vendor Tax PIN / VAT ID.
	• Approval Routing: Flags invoices exceeding $1,000 for Finance Manager sign-off.
• Interactive Document Audit Dashboard: Built with Gradio so finance teams can upload any invoice/receipt image for real-time extraction and compliance auditing.

🛠️ Tech Stack

• Language: Python
• Multimodal AI & Validation: Google GenAI SDK (gemini-3.5-flash-lite), Pydantic
• Image & Data Processing: Pillow (PIL), Pandas
• Web Interface: Gradio

💻 How to Run (Zero-Install via Google Colab)

1. Click the Open in Colab badge at the top of intelligent_document_processing.ipynb.
2. Obtain a free API key from Google AI Studio.
3. Run all cells sequentially and enter your GEMINI_API_KEY when prompted.
4. Use the live Gradio UI to test the built-in sample invoice or upload your own receipt/invoice image.
