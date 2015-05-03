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
      "id": "553bf77328d94985292b331d",
      "first_name": "John",
      "last_name": "Smith",
      "nickname": "Johnny",
      "short_desc": "Short description",
      "description": "Description",
      "phone": "1234567",
      "email": "john@example.com",
      "source_url": "",
      "video_url": "https://youtu.be/7nm8suNxLFQ",
      "facebook_url": "facebook.com",
      "wechat_id": "wechat_id",
      "whatsapp_id": "whatsapp_id",
      "cities": [
        "Phnom Penh"
      ],
      "vehicles": [
        "Tuk Tuk"
      ],
      "languages_spoken": [
        "English",
        "Khmer"
      ],
      "languages_written": [
        "English",
        "Khmer"
      ],
      "created_at": "2015-04-26T12:22:11.000Z"
    }
  ]
}
```