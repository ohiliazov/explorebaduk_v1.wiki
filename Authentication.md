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