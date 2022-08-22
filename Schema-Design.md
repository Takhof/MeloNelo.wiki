`pk` = Primary Key  
`ref: >` = Many to one  
`ref: <` = One to many  
`ref: -` = One to one

#Performer Table
```
Table performers {
    id int [pk]
    name varchar(255) [not null]
    password varchar(72) [not null]
    pricehour int
    created_at timestamp [not null] [default current timestamp]
    updated_at timestamp [not null] [default current timestamp]
    description string(500)
} 
```

# Users Table

```
Table users {
    id int [pk]
    name varchar(255) [not null]
    password varchar(72) [not null]
}
```

# Performance Table

```
Table performance {
    id int [pk]
    performance_id [ref: - owners.id, not null]
    remaining_goal int
    goal_met boolean
}
```