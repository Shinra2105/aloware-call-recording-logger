# VoIP Call Recording & Transcript Logger

Description: Ensures 100% visibility of voice interactions within the CRM. When a call finishes in Aloware (VoIP), this workflow instantly attaches the call details to the customer's profile in Kommo.

Key Features:

Tag-Based Filtering: Only processes calls for leads with specific tags (e.g., specific active campaigns) to save resources.

Data Extraction: Uses a Code Node to safely extract the direct_recording_url, last_engagement_text (summary), and agent name from the complex Aloware JSON payload.

Timeline Injection: formats the data into a readable Note and pushes it to the Kommo CRM endpoint /notes
