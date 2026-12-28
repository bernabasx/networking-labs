# Lab 2: Blocking Students from Admin with an ACL

## Goal
Students must not reach Admin, but Admin can still ping Students.

## Rules
    access-list 100 permit icmp 192.168.50.0 0.0.0.127 192.168.50.192 0.0.0.15 echo-reply
    access-list 100 deny ip 192.168.50.0 0.0.0.127 192.168.50.192 0.0.0.15
    access-list 100 permit ip any any
    interface g0/0
     ip access-group 100 in

## Problems and fixes
1. With only the deny line, the hidden "deny all" blocked everything from Students. I added "permit ip any any".
2. A broad permit line let Students ping Admin. I found it with "show access-lists" and rebuilt the list.

## Result
![Rules](acl-rules.png)
![Pings](acl-pings.png)
