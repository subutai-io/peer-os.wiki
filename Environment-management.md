Multiple environments can be erected, destroyed and modified on a peer

REST API
--------

0) Authenticate  
`POST /login` ( x-www-form-urlencoded params)

   `username` and `password`

1) Create environment   
`POST /rest/v1/environments `

   Form parameter `topology`:

   ```
   {
     "name": "my-awesome-environment",
     "sshKey": "place-your-ssh-key-here",
     "nodes": [
         {
           "hostname": "my-awesome-container",
           "quota": {
           "containerSize": "TINY"
         },
           "templateId": "place-template-id-here",
           "resourceHostId": "place-rh-id-here",
           "peerId": "place-peer-id-here" 
         }
      ]
   }
   ```
   simplified version for local peer only (_local peer and management host are used by default, template is looked up by name among **verified** templates only, container size by default is TINY_):
   ```
   {
     "name": "my-awesome-environment",
     "nodes": [
         {
           "hostname": "my-awesome-container",
           "templateName": "ubuntu16"
         }
      ]
   }
   ```
2) Modify environment: add 1 container to existing environment  

   `PUT /rest/v1/environments/{environment-id} `

   Form parameter `topology`:

   ```
   {
     "nodes": [
         {
           "hostname": "my-awesome-container",
           "templateName": "ubuntu16"
         }
      ]
   }
   ```

3) List environments  
   `GET /rest/v1/environments/`

4) Destroy environment  
   `DELETE /rest/v1/environments/{environment-id}`

5) Destroy container  
`DELETE /rest/v1/environments/containers/{container-id}`  

<!--
PARENT_PATH: /Automation
ORIGIN: github
-->

