# Serverless REST API on AWS — SAA-C03 Graduation Project

> **إزاي تستخدم الملف ده:** كل عنوان تحته سؤال أو تعليمات بين أقواس مربعة. اكتب تحت كل عنوان إجابتك إنت بكلامك (عربي أو إنجليزي، الاتنين مقبولين). لما تخلص امسح الأسطر اللي بين أقواس.

**Student:** Omar Ramadan
**Course:** AWS Solutions Architect – Associate (SAA-C03) — Manara
**Date:** [التاريخ]

---

## 1. Project Overview

[اكتب 3-5 أسطر: إيه المشروع، وبيحل مشكلة إيه، ومين المستخدم. مثال: REST API لإدارة بيانات عملاء، المستخدم بيسجل ويدخل ويضيف سجلاته ويقراها، والـ API لازم تعرف مين بيبعت قبل ما تنفّذ.]

## 2. Architecture Diagram

![Architecture](diagram/architecture.png)

[حط هنا صورة الرسمة اللي رسمتها في draw.io. الملف diagram/architecture.drawio فيه المسودة.]

```mermaid
flowchart LR
    U[Client / Postman] --> CF[CloudFront]
    CF --> APIGW[API Gateway REST API]
    APIGW -->|Cognito Authorizer| COG[Cognito User Pool]
    APIGW --> L1[Lambda: createItem]
    APIGW --> L2[Lambda: getItem]
    APIGW --> L3[Lambda: listItems]
    APIGW --> L4[Lambda: updateItem]
    APIGW --> L5[Lambda: deleteItem]
    L1 --> DDB[(DynamoDB: Items table)]
    L2 --> DDB
    L3 --> DDB
    L4 --> DDB
    L5 --> DDB
    APIGW -. X-Ray trace .-> XR[X-Ray]
    L1 -.-> XR
    DDB -.-> XR
```

## 3. AWS Services Used and Why

[لكل خدمة سطرين: بتعمل إيه في المشروع ده، وليه اخترتها بدل بديل تاني. الغلط الشائع إنك تكتب تعريف الخدمة — المطلوب قرارك إنت.]

| Service | Role in this project | Why this service |
|---|---|---|
| Amazon Cognito | [اكتب] | [اكتب] |
| Amazon API Gateway | [اكتب] | [اكتب] |
| AWS Lambda | [اكتب] | [اكتب] |
| Amazon DynamoDB | [اكتب] | [اكتب] |
| Amazon CloudFront | [اكتب] | [اكتب] |
| AWS X-Ray | [اكتب] | [اكتب] |

## 4. Request Flow

[اكتب الرحلة خطوة خطوة من أول ما المستخدم يبعت request لآخر ما الرد يرجع. اكتبها كنقاط مرقّمة، واذكر في كل خطوة مين بيعمل إيه وإيه اللي يحصل لو فشلت.]

1. [المستخدم يعمل sign-in على Cognito وياخد JWT]
2. [يبعت request للـ API مع التوكن في الهيدر Authorization]
3. [API Gateway يشغّل الـ authorizer ويتأكد من التوكن]
4. [لو التوكن غلط: 401 ومفيش Lambda تشتغل]
5. [لو صح: الـ Lambda تتنفّذ بالـ user id من التوكن]
6. [الـ Lambda تقرا أو تكتب في DynamoDB]
7. [الرد يرجع JSON]

## 5. Data Model

[اكتب تصميم الجدول: اسم الجدول، الـ partition key، الـ sort key، وأي GSI وليه. واكتب مثال عنصر واحد كـ JSON.]

```
Table: Items
Partition key: userId (String)
Sort key: itemId (String)
GSI: [اسم الـ GSI] — partition key: [ ] sort key: [ ] — يستخدم لإيه
```

[مثال عنصر:]

```json
{
  "userId": "user-123",
  "itemId": "item-001",
  "title": "...",
  "status": "...",
  "createdAt": "..."
}
```

## 6. Security Design

[اكتب: إزاي بتتأكد من هوية المستخدم، وإزاي كل مستخدم يشوف بياناته بس، وإيه أقل صلاحيات لكل مكوّن. اذكر الـ IAM role بتاعة الـ Lambda بتقدر تعمل إيه بالظبط ومش قادرة تعمل إيه.]

- Authentication: [Cognito، JWT، مدة التوكن]
- Authorization: [الـ user id جاي من التوكن، والاستعلام مقيد بيه]
- Least privilege: [صلاحيات الـ Lambda على جدول واحد بس]
- Protection: [throttling على API Gateway، وليه مش WAF]

## 7. Cost Considerations

[اكتب إيه اللي بيدخل في الـ Always Free وإيه اللي بيتحاسب، وإيه اللي عملته عشان التكلفة تفضل صفر.]

## 8. Testing

[اكتب إزاي تختبر الـ API: إيه الطلبات اللي جربتها وإيه الرد المتوقع. لو لسه ما بنيتش، اكتب حالات الاختبار المخططة.]

| Test | Request | Expected |
|---|---|---|
| Sign-up | POST /auth | [ ] |
| Unauthorized call | GET /items بدون توكن | 401 |
| Create item | POST /items + token | 201 |
| List items | GET /items + token | 200 وitems بتاعت المستخدم بس |

## 9. What I Would Improve Next

[اكتب 3 حاجات: مثلاً pagination، أو caching في API Gateway، أو CI/CD، أو رصد بـ CloudWatch alarms. ده بيثبت إنك فاهم حدود الحل.]
