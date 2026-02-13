# All issues
### Open Topics
```
field: Spec_tags
min: 2
filter: %pageid% ~ topics:*
```

```
field: Status_tags
filter: %pageid% ~ topics:*
```

```
cols    : %title%, Spec_tags, Owner_tags, Added_dt, Status_tags, Action
headers : Summary, Spec, Owner, Added, Status, WG Action
filter  : %pageid% ~ topics:*
filter  : %pageid% !~ *:new-topic
sort    : Added_dt
```
