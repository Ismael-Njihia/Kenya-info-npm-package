# 🇰🇪 kenya-info2

**kenya-info2** is a lightweight JavaScript wrapper for the [Kenya Info API](https://github.com/Ismael-Njihia/Kenya-info-api), providing easy access to data about **counties**, **constituencies**, and **wards** in Kenya.  
It simplifies fetching regional data for applications, research, and location-based services.

---

## 📦 Installation

```bash
npm install kenya-info2

import {
  getCounties,
  getCountyDetails,
  getConstituencies,
  getConstituencyDetails,
  getWards,
  getWardDetails,
  checkAPIHealth
} from "kenya-info2";

(async () => {
  const counties = await getCounties();
  console.log("Counties:", counties);

  const county = await getCountyDetails(1);
  console.log("County Details:", county);

  const constituencies = await getConstituencies(1);
  console.log("Constituencies:", constituencies);

  const health = await checkAPIHealth();
  console.log("API Health:", health);
})();


Available Functions
Function	Description
getCounties()	Returns a list of all Kenyan counties
getCountyDetails(countyId)	Returns details of a specific county
getConstituencies(countyId)	Returns constituencies within a given county
getConstituencyDetails(constituencyId)	Returns details of a specific constituency
getWards(constituencyId)	Returns wards under a constituency
getWardDetails(wardId)	Returns details of a specific ward
checkAPIHealth()	Checks if the API is online and responsive

Example Output

Sample Response for getCounties()

{
    "success": true,
    "data": [
        {
            "id": "6908ea00b854bc22ec3e04b9",
            "code": 1,
            "name": "Mombasa",
            "capital": "",
            "population": 0,
            "area": 0,
            "created_at": "2025-11-03T17:44:32.571Z",
            "updated_at": "2025-11-03T17:44:32.571Z"
        },
        {
            "id": "6908ea00b854bc22ec3e04ba",
            "code": 2,
            "name": "Kwale",
            "capital": "",
            "population": 0,
            "area": 0,
            "created_at": "2025-11-03T17:44:32.571Z",
            "updated_at": "2025-11-03T17:44:32.571Z"
        },
API Base URL

All data is sourced from the official Kenya Info API
.
You can also call the endpoints directly if needed.

Base URL:

https://kenya-info-api.onrender.com/api/v1

 The API Repository
The full backend powering this package is mine, open-source and publicly available:
👉 Kenya Info API Repository: https://github.com/Ismael-Njihia/Kenya-info-api

We welcome contributions from everyone — whether you’re:


A developer building apps that need county or ward-level data


A student or learner exploring API development or open data


A researcher or NGO collecting accurate local data


A civic innovator building tools for governance, transparency, or mapping


You can help by:


Adding endpoints such as get counties by name or code


Improving or expanding missing data: Esp the wards, area covered by counties, capital of the counties


Suggesting or implementing new datasets and enhancements


Writing examples or documentation to make the API more useful


This project is open to everyone willing to explore, build, and make an impact in Kenya’s open data space 🇰🇪💻.
Fork it, explore it, and make something meaningful!

💡 Use Cases


Educational and civic data platforms


Kenyan GIS and mapping applications


County-level analytics dashboards


Regional insights and research tools



🧑‍💻 Author
Ismael Njihia
Software Developer & Designer
📧 ismaelnjihia@gmail.com

🪪 License
MIT License © 2025 Ismael Njihia

Made with ❤️ for Kenya — Open for Everyone to Learn, Build, and Contribute.
























