# Login message

```
auth login <user_id> <token>
```

### Parameters
* user_id - user's identifier stored in database
* token - authentication token

### Example
* user_id = 713
* token = kvmCATy7Xm2CnHptmsyVFzjGZeqyoSeoFkf6cIjQyYJWRBNzYqAhXX4oJBMdHMZ2

```
auth login 713 kvmCATy7Xm2CnHptmsyVFzjGZeqyoSeoFkf6cIjQyYJWRBNzYqAhXX4oJBMdHMZ2
```

#### Response examples
```
OK auth login: logged in
ERROR auth login: already logged in
ERROR auth login: user not found
ERROR auth login: invalid token
```

# Logout message

```
auth logout
```

#### Response examples
```
OK auth logout: logged out
ERROR auth logout: not logged in
```

# Auth message flow example explained

```
>>> python client.py
### Welcome messages show who is online and open challenges
### Currently John Doe#2 is online
< sync challenges []
< sync players ["ID[2]NM[John Doe#2]RT[324]"]

### Login as John Doe#1
### Now there are two users online
> auth login 1 abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ000000000001
< OK auth login: logged in
< sync players ["ID[2]NM[John Doe#2]RT[324]", "ID[1]NM[John Doe#1]RT[1252]"]

### Logout
### Now only John Doe#2 is online
> auth logout
< OK auth logout: logged out
< sync players ["ID[2]NM[John Doe#2]RT[324]"]
```