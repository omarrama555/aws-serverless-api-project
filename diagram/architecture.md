# Diagram spec — ارسم دي في draw.io

1. افتح https://app.diagrams.net واختار Blank Diagram.
2. فعّل AWS shapes: من أيقونة + في الشمال → Networking → AWS.
3. حط المربعات دي بالترتيب من الشمال لليمين:
   - Client (مستخدم/Postman)
   - CloudFront
   - API Gateway (REST API)
   - Cognito User Pool — فوق API Gateway بشوية، وعليه سهم لـ API Gateway مكتوب عليه "JWT authorizer"
   - خمس مربعات Lambda تحت بعض: createItem / getItem / listItems / updateItem / deleteItem
   - DynamoDB table — على اليمين، وكل Lambda ليها سهم عليه
   - X-Ray — تحت، وأسهم متقطعة من API Gateway وLambda وDynamoDB
4. اكتب على كل سهم إيه اللي بيمشي عليه (HTTPS، JSON، توكن).
5. صدّر: File → Export as → PNG، وحطها في نفس الفولدر باسم architecture.png.
6. احفظ الملف نفسه كـ architecture.drawio وارفعه في الريبو.
