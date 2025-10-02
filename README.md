# AI-Enhanced Lead Generation Tool

This project demonstrates how to improve lead data by cleaning duplicates, ranking leads by potential business value, and exporting them for sales teams. It was created as part of the Caprae Capital pre-work handbook submission.

---

## 🚀 Features
- **Data Cleaning** → Removes duplicate entries.
- **Lead Scoring** → Assigns a weighted score (70% revenue + 30% employees).
- **Ranking** → Sorts leads by highest potential value.
- **Exporting** → Saves results into a clean, ranked CSV file.

---

## 📂 Files in this Repository
- `leads.csv` → Sample input dataset with raw leads.
- `Index.ipynb` → Jupyter Notebook with the full workflow.
- `ranked_leads.csv` → Output file with cleaned and ranked leads.
- `README.md` → This documentation.

---

## 🛠 How to Run
1. Clone this repository  
   ```bash
   git clone https://github.com/your-username/caprae-lead-generation-tool.git
   cd caprae-lead-generation-tool
   ```

2. Install required library  
   ```bash
   pip install pandas
   ```

3. Open and run the notebook  
   ```bash
   jupyter notebook lead_generation.ipynb
   ```

4. View the ranked leads in `ranked_leads.csv`.

---

## 🎯 Why This Matters
Sales and acquisition teams waste valuable time on messy, unranked lead data.  
This tool helps by:  
- Cleaning duplicate records.  
- Prioritizing high-value companies.  
- Exporting a ready-to-use dataset for outreach.  

This improves efficiency, targeting accuracy, and ultimately, deal success rates.
