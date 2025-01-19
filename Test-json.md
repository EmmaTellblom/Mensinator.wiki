## Example JSON Structure for Mensinator

```json
{
  "periods": [
    {
      "id": "integer",
      "date": "string",
      "period_id": "integer" // Groups dates into one cycle
    }
    // ... more period objects
  ],
  "symptoms": [
    {
      "id": "integer",
      "symptom_name": "string",
      "active": "integer"
    }
    // ... more symptom objects
  ],
  "symptom_date": [
    {
      "id": "integer",
      "symptom_date": "string",
      "symptom_id": "integer"
    }
    // ... more symptom_date objects
  ],
  "ovulations": [
    {
      "id": "integer",
      "date": "string"
    }
    // ... more ovulation objects
  ],
  "app_settings": [
    {
      "DO NOT EDIT THIS SECTION!"
    }
    // ... more app_settings objects
  ]
}
