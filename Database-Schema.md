
[Database Picture](https://dbdiagram.io/d/6200174085022f4ee548241d)


```
Table Users {
  id integer [primary key]
  email email [not null, unique]
  hashedPassword string [not null]
  userName string [unique, not null]
  businessOwner boolean
  createdAt timestamp
  updatedAt timestamp
}

Table Reviews {
  id integer [primary key]
  title string [not null, unique]
  reviewText text [not null]
  rating integer [not null]
  businessId integer [not null]
  userId integer [not null]
  createdAt timestamp
  updatedAt timestamp
}

Table Business {
  id integer [primary key]
  title varchar [not null, unique]
  ownerId integer [not null]
  description text [not null]
  address varchar
  city varchar
  state varchar
  zipCode varchar
  latitude decimal
  longitude decimal
  imgs array
  businessTypeId int
  createdAt timestamp
  updatedAt timestamp
}

Table BusinessType{
  id integer [primary key]
  name string 
}

Ref: Business.ownerId > Users.id
Ref: Reviews.userId > Users.id

// Ref: "GroupOfCollections"."userId" - "Users"."id"

Ref: Reviews.businessId > Business.id

Ref: Business.businessTypeId > BusinessType.id
```