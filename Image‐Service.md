# Image service agent

## Retrieve images by label 

Look up available image labels

```
curl -X 'GET' \
  'http://localhost:8001/labels' \
  -H 'accept: application/json'
```

```
{
  "labels": {
    "0": "bladder",
    "1": "femur-left",
    "2": "femur-right",
    "3": "heart",
    "4": "kidney-left",
    "5": "kidney-right",
    "6": "liver",
    "7": "lung-left",
    "8": "lung-right",
    "9": "pancreas",
    "10": "spleen"
  },
  "count": 11,
  "dataset": "OrganSMNIST"
}
```
<img width="1442" height="942" alt="Screenshot 2025-11-07 204609" src="https://github.com/user-attachments/assets/54cb9f06-1ad1-4c03-bd78-7145d7a51176" />

