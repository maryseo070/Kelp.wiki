Coral Reefs:
- id
- location
- name 
  has many:
    - reviews
    - photos 

Photos:
- id
- img_url
  belongs to:
    - user 
    - review

Reviews:
- id
- title
- body
  belongs to:
    - author
    - coral reef 

imageable polymorphic table:
- name
- imageable_id
- imageable_type
  
