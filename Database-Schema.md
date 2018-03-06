## Coral Reefs:
- t.integer: id
- t.string: location
- t.string: name 
- has many:
    - reviews
    - photos 

## Users:
- t.string: username
- t.integer: id
- t.string: email 
- t.string: password_digest
- t.string: session_token
- t.timestamps

## Photos:
- t.integer: id
- t.string: img_url
- belongs to:
    - user 
    - review

## Reviews:
- t.integer: id
- t.string: title
- t.string: body
- belongs to:
    - author
    - coral reef 

## imageable polymorphic table:
- t.string: name
- t.integer: imageable_id
- t.string: imageable_type
  
