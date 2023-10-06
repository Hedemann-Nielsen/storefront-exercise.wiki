# app.js

## intiApp()
køre getProductCategories som henter alle categorierne fra Api'et.
**Kalder** BuildCategories(data, id).    

## CreateCategories(data, id)
Hent element id (categoriesNav) fra HTML
* **ul:** Opret et ul tag (categoriesNav ul).
* **li:** Opret et li tag (categoriesNav ul li).
* **a:** Opret et a tag(link) (categoriesNav ul li a). inden i a skal der kategorinavn ligge.
* **Placering:** Alle de ovenstående elementer skal øverst på webstedet efter hinanden inden i id categoriesNav.
* **Hændelseshåndtering:** Når brugeren trykker på "kategorinavn" knappen, skal getProductsByCategory(category)kaldes.
