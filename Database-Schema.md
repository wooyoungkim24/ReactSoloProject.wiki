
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

Table Businesses {
  id integer [primary key]
  title varchar [not null, unique]
  ownerId integer [not null]
  description text [not null]
  webAddress varchar
  city varchar
  state varchar
  zipCode varchar
  latitude decimal
  longitude decimal
  imgs array
  businessTypeId int
  amenitiesId int
  phoneNumber varchar
  createdAt timestamp
  updatedAt timestamp
}

Table BusinessTypes {
  id integer [primary key]
  name string 
}
Table Amenities {
  id integer [primary key]
  reservations boolean
  takeout boolean
  delivery boolean
  staffWearsMasks boolean
  vegetarianOptions boolean
  streetParking boolean
  acceptsCreditCards boolean
  veganOptions boolean
  masksRequired boolean
  noisy boolean
  selfService boolean
  BYOB boolean  
}

Ref: Businesses.ownerId > Users.id
Ref: Reviews.userId > Users.id
Ref: Businesses.amenitiesId - Amenities.id

// Ref: "GroupOfCollections"."userId" - "Users"."id"

Ref: Reviews.businessId > Businesses.id

Ref: Businesses.businessTypeId > BusinessTypes.id



Ref: "BusinessTypes"."id" < "BusinessTypes"."name"