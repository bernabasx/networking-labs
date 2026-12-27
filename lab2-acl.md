# Lab 2: Blocking Students from Admin with an ACL

## Goal
Students must not reach Admin, but can still reach Office.

## Rules
    access-list 100 deny ip 192.168.50.0 0.0.0.127 192.168.50.192 0.0.0.15
    access-list 100 permit ip any any
    interface g0/0
     ip access-group 100 in

## Problem and fix
I added only the deny line, so the hidden "deny all" blocked everything from Students. Adding "permit ip any any" fixed it.

## Result
![Rules](acl-rules.png)
![Pings](acl-pings.png)
