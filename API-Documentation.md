## Base URL

All URLs referenced in the documentation have the following base:

`http://api.cambodiansmiles.com/api`

## Resources

### Drivers

**List Drivers** Returns a list of drivers.

Definition: `GET http://api.cambodiansmiles.com/api/drivers`

Example Response:

```json
{
    "drivers":[
      {
        "_id": "5535d00bdd66849e0e7b7acb",
        "description": "test test",
        "phone": "98765432",
        "email": "test@dritgo.com",
        "avaliable": true,
        "video_url": "http://www.youtube.com/watch?v=4eYSpIz2FjU",
        "driver_source_url": "",
        "facebook": "",
        "nickname": "",
        "short_desc": "",
        "wechat": "",
        "whatsapp": "",
        "avatar":
        {
            "public_id": "aftiqlomu02kmnet7bc2",
            "version": 1429691032,
            "width": 259,
            "height": 194,
            "format": "jpg",
            "resource_type": "image",
            "url": "http://res.cloudinary.com/dauggf8ws/image/upload/v1429691032/aftiqlomu02kmnet7bc2.jpg",
            "secure_url": "https://res.cloudinary.com/dauggf8ws/image/upload/v1429691032/aftiqlomu02kmnet7bc2.jpg"
        },
        "created_at": "2015-04-21T04:20:27.000Z",
        "area":
        [
            {
                "_id": "55418805110eaff90939513d",
                "name": "DaMaLu"
            }
        ],
        "vehicle":
        [
            {
                "_id": "554187f7110eaff90939513c",
                "name": "Lorry"
            }
        ],
        "language_written":
        [
            {
                "_id": "554187ea110eaff90939513b",
                "name": "English"
            }
        ],
        "language_spoken":
        [
            {
                "_id": "554187ea110eaff90939513b",
                "name": "English"
            }
        ],
        "address":
        {
            "country": "zz",
            "postcode": "zz",
            "state": "zz",
            "street1": "zz",
            "suburb": "zz"
        },
        "name":
        {
            "last": "Me",
            "first": "Hello"
        }
      }
  ]
}
```