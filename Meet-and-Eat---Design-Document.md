# Meet and Eat - Design Document

## Overview

**Project Name**: Meet & Eat (may change later)
**Team Members**:  Jay, Nicole, Vi, Jane
**Trello Board**: [https://trello.com/b/rBQb5mCt/meet-and-eat-app](https://trello.com/b/rBQb5mCt/meet-and-eat-app)**

An app where user can set up a profile with interests, diet restrictions and saved restaurants list, and find other users nearby to dine together.

## Components

```mermaid
graph TD
App --> Header;
App-->Home;
Home-->Login;
Home --> Dashboard ;
Header-->NavMenu;
App-->Profile;
Dashboard-->DiningMateSearch;
Dashboard-->DiningMateList
DiningMateList-->DiningMate
Profile-->RestaurantList
```

### Dashboard

Component might be better named `DiningMateDashboard`. 

There will be three functional UI Elements:

1. Input Text Field
2. Submit Button
3. My location Button

When either button is clicked, we expect to obtain a `locationToSearch` that has properties `latitude` and `longitude`

```js
const locationToSearch = {
  latitude: 37.23423,
  longitude: 83.44325,
};
```

`locationToSearch`  will be used to match with other users' restaurant preferences:  `restaurantsList`

Presuming a single user looks something like this:

```js

const exampleUser = {
  _id: '1234123412344',
  name: 'John Doe',
  email: 'johndoe@example.org',
  password: '0123456789abcdef',
  zipcode: '90210',
  interests: ['Video Games', 'Music'],
  dietRestrictions: 'gluten-free',
  restaurantsList: [
     {
        name: 'The Kimbap',
        address: `400 S Western Ave Ste 102, Los Angeles, CA 90020`,
        latitude: 34.0668582,
        longitude: -118.3095692
     }
  ]
}
```

In order to do a search, we'll have to go through each user's `restaurantsList` property and return the user if one or more  restaurants in the `restaurantsList` is below a certain distance threshold from the `locationToSearch`.

The returned result may be look like this:

```js
const matchedUsers = [
  {
    _id: '123142543abcdfef',
    restaurantsMatched: [
      {
        name: 'The Kimbap',
        address: `400 S Western Ave Ste 102, Los Angeles, CA 90020`,
        latitude: 34.0668582,
        longitude: -118.3095692
      }
    ]
  }
]
```

## Backend Models

### User

```js
// ./server/models/User.js
const mongoose = require('mongoose');
const {Schema} = mongoose;

var userSchema = new Schema({
  name: {type: String, unique: true, required: true},
  email: {type: String, unique: true, required: true},
  password: String,
  zipcode: String,
  interests: [String],
  dietRestrictions: String,
  restaurantsList: [{ type: Schema.Types.ObjectId, ref: 'Restaurant'
});

module.exports = mongoose.export('User', userSchema);
```

### Restaurant

[Using GeoJSON](https://mongoosejs.com/docs/geojson.html)
```js
// ./server/models/Restaurant.js
const mongoose = require('mongoose');
const {Schema} = mongoose;

const pointSchema = new mongoose.Schema({
  type: {
    type: String,
    enum: ['Point'],
    required: true
  },
  coordinates: {
    type: [Number],
    required: true
  }
});

var restaurantSchema = new Schema({
  name: {type: String, required: true},
  address: {type: String, unique: true, required: true},
  location: {
    type: pointSchema,
    required: true
  },
  users: [{type: [Schema.Types.ObjectId]}]
})

module.exports = mongoose.model('Restaurant', restaurantSchema)
```

## Backend APIs

### User Stories

#### Unauthenticated

1. User registers a new account

#### Authenticated

1. User submits profile form in `Profile`
2. User adds a restaurant via `RestaurantPicker`
3. User does a search for a dining mate in `Dashboard`
4. Get list of restaurants

### Endpoints
#### Authenticated
##### Dining Mate Search
This will be used in the `Dashboard` component for user searching for a dining mate.

- `GET /api/mate-search/:lat/:long`
- `GET /api/mate-search/:zipcode(\\d{5})`

Response will be be an array of mate results:
```json
[
  {
    "_id": "objectid_string",
    "name": "Name 1",
    "interests": ["music", "coding"],
    "dietRestrictions": "none",
    "restaurantsList": [
      {
        "name": "Restaurant 1",
        "address": "123 Coder Way"
        "coords": {
          "latitude": 1.23,
          "longitude": 4.56
        }
      }
    ]
  }
]
```

##### Restaurant Search Listing
Get list of restaurants for a certain location. To implement this we will use [Yelp API](https://www.yelp.com/developers/documentation/v3/business_search).

- `GET /api/restaurant-search/:term/:location`

Example Response for Yelp endpoint at `GET https://api.yelp.com/v3/businesses/search`:
```json
{
  "total": 8228,
  "businesses": [
    {
      "rating": 4,
      "price": "$",
      "phone": "+14152520800",
      "id": "E8RJkjfdcwgtyoPMjQ_Olg",
      "alias": "four-barrel-coffee-san-francisco",
      "is_closed": false,
      "categories": [
        {
          "alias": "coffee",
          "title": "Coffee & Tea"
        }
      ],
      "review_count": 1738,
      "name": "Four Barrel Coffee",
      "url": "https://www.yelp.com/biz/four-barrel-coffee-san-francisco",
      "coordinates": {
        "latitude": 37.7670169511878,
        "longitude": -122.42184275
      },
      "image_url": "http://s3-media2.fl.yelpcdn.com/bphoto/MmgtASP3l_t4tPCL1iAsCg/o.jpg",
      "location": {
        "city": "San Francisco",
        "country": "US",
        "address2": "",
        "address3": "",
        "state": "CA",
        "address1": "375 Valencia St",
        "zip_code": "94103"
      },
      "distance": 1604.23,
      "transactions": ["pickup", "delivery"]
    },
  ],
  "region": {
    "center": {
      "latitude": 37.767413217936834,
      "longitude": -122.42820739746094
    }
  }
}
```