.. AI Resume Screening Engine documentation master file.

Welcome to the AI Resume Screening Engine Documentation!
===========================================================

An automated, event-driven recruiting pipeline designed to intercept applicant resumes, 
normalize multi-format documents, evaluate candidate competencies against dynamic Job Descriptions (JDs), 
and generate structured analysis data. 

Built using **n8n** for workflow orchestration and **Gemini 2.5 Flash** for low-latency semantic logic.

.. toctree::
   :maxdepth: 2
   :caption: Contents:

System Architecture
-------------------
The pipeline handles edge cases like non-standard file formats, parallel asset aggregation, and string sanitation:

1. **Ingestion & Routing:** A Gmail Trigger polls the inbox, saving binary data to Google Drive. A conditional Switch node evaluates the document's ``mimeType`` to separate Word (DOCX) streams from native PDFs.
2. **Data Conditioning:** Word files are dynamically converted via the Google Drive v3 API before extraction. A parallel branch fetches the master Job Description.
3. **Semantic Analysis:** An HTTP POST request passes unified payloads to the ``gemini-2.5-flash:generateContent`` engine under rigid constraints.
4. **Sanitation & Logging:** A JavaScript execution block strips markdown code blocks via regex, parsing raw JSON to log attributes straight to Google Sheets.

Target JSON Schema
------------------
The text engine returns a structured interface mapped directly to the database layer:

.. code-block:: json

   {
     "strengths": ["Strong Linux architecture background"],
     "weaknesses": ["No explicit CI/CD workflow history"],
     "risk": { "level": "Low", "explanation": "Requires baseline cloud scaffolding tools onboarding." },
     "score": 85,
     "justification": "Candidate profiles match target domain vectors tightly."
   }

Deployment Steps
----------------
To deploy the engine locally:

* Import the ``Resume-Screening.json`` file directly into your local n8n instance.
* Link your target Google API OAuth2 credentials inside the workspace node controls.
* Append your private Google AI Studio key to the semantic processing gateway parameters.
