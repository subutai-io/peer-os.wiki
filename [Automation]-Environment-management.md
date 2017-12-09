Multiple environments can be erected, destroyed and modified on a peer

REST API
--------

0) Authentication:
`POST /login` ( x-www-form-urlencoded params):

`username` and `password`

1) (TO BE SIMPLIFIED!!!) Create environment: 
`POST /rest/v1/environments `
```
{
  "name": "my-awesome-environment",
  "sshKey": "place-your-ssh-key-here",
  "placement": {
    "place-peer-id-here": [
      {
        "name": "my-awesome-container",
        "quota": {
          "containerSize": "TINY"
        },
        "hostId": "place-rh-id-here",
        "templateId": "place-template-id-here"
      }
    ]
  }
}
```
simplified version for local peer only (_local peer and management host are used by default, template is looked up by name among **verified** templates only_):
```
{
  "name": "my-awesome-environment",
  "placement": {
    "local": [
      {
        "name": "my-awesome-container",
        "templateName": "ubuntu16"
      }
    ]
  }
}
```
2) (TO BE SIMPLIFIED!!!) Modify environment: add 1 container to existing environment
`PUT /rest/v1/environments/{environment-id} `
```
{
  "placement": {
    "local": [
      {
        "name": "my-awesome-container",
        "templateName": "ubuntu16"
      }
    ]
  }
}
```

3) List environments
`GET /rest/v1/environments/`

4) Destroy environment
`DELETE /rest/v1/environments/{environment-id}`

5) Destroy container
`DELETE /rest/v1/environments/containers/{container-id}`