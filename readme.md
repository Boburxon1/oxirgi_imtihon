2. Kitoblar Katalogi
Maqsad:
Kitoblar katalogi va mavjud kitoblarni filter qilish.
Model:
Book:
title (CharField)
author (CharField)
price (DecimalField)
is_available (BooleanField)
created_at (DateTimeField)
finished_at (DateTimeField )
API endpointlar:
GET /books/ — barcha kitoblar
query param: ?available=true
POST /books/
GET /books/{id}/
PUT/PATCH /books/{id}/
DELETE /books/{id}/
Qo‘shimcha:
price > 0 validatsiya
Permissions:
GET hamma uchun (AllowAny)
POST/PUT/DELETE faqat IsAdminuser

Auth:
Register + Login endpoint
Swagger (drf-spectacular):
Barcha endpointlar hujjatlashtirilgan bo‘lishi kerak.
Swagerda taqdim etilishi kerak .
