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
  "drivers": [
    {
      "_id": "553bf77328d94985292b331d",
      "whatsapp": "whatsapp_id",
      "wechat": "wechat_id",
      "facebook": "facebook.com",
      "avatar_url": "http://cambodiansmiles.com/assets/images/avatar/1.jpg",
      "video_url": "https://youtu.be/7nm8suNxLFQ",
      "avaliable": true,
      "driving_years": 10,
      "description": "Long description",
      "phone": "1234567",
      "email": "john@example.com",
      "driver_source_url": "",
      "nickname": "Johnny",
      "short_desc": "Short description",
      "created_at": "2015-04-26T04:22:11.000Z",
      "area": ["Siem Reap", "Phnom Penh"],
      "vehicle": ["Tuk Tuk", "Taxi"],
      "language_written": ["English", "Khmer"],
      "language_spoken": ["English", "Khmer"],
      "address": {
        "country": "Cambodia",
        "postcode": "12345",
        "state": "Cambodia",
        "street1": "Cambodian Street 1",
        "suburb": "Cambodia"
      },
      "name": {
        "last": "Smith",
        "first": "John"
      }
    }
  ]
}
```