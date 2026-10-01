The CV exporter uses a HTML template with Jinja2 tags (as provided by Django) to render required CV documents for consultant offers to customers.

On the CV exporter page, select the profile you want to manage and the template you want to render it with:

<img width="1170" height="310" alt="Profile and template selection" src="https://github.com/user-attachments/assets/f6a9a966-99d0-42fd-9a7e-685c358525f3" />

Click on "Preview" to generate an on-the-fly HTML version of the export and display it in the page:

<img width="1177" height="914" alt="Preview" src="https://github.com/user-attachments/assets/23026fe7-d095-431d-a212-0191a6f899b9" />

Click on "Export" to generate a rendered page of the CV which can be printed or saved as PDF using the browser's internal print feature. We recommend to turn off the printing of header and footers.

For more details on the PDF generation and template design, check out the [template documentation](./Templates)