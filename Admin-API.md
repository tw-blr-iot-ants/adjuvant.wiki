# Beverage API
### Get all beverages

* **URL**
    /api/beverages/
* **Method:**
    `GET`
* **Success Response:**
    Will return a list of beverage objects.
    * **Code:** 200 <br />
    **Content:** `[ { _id: '56043ae8e6b544b76f697d87', name: 'Tea', cost: 10, available: true, __v: 0 }]`

### Get a beverage

* **URL**
    /api/beverages/:id
* **Method:**
    `GET`
* **Success Response:**
    Will return a beverage object.
    * **Code:** 200 <br />
    **Content:** `{ _id: '56043ae8e6b544b76f697d87', name: 'Tea', cost: 10, available: true, __v: 0 }`