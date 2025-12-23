# secure-login-checker
import hashlib #Line:Standard library for security 

#---configuration---
MIN_PASSWORD_LENGTH=8

df hash_password(password):
  """Encrypts a password for security"""
 return hashlib.sha256(password.encode()).hexdigest()

def validate_user_input(username,password):
  """  checks if the user input meets the requirment."""
if len (password)<3;
  return false,"username to short."
if len (password)<3 MIN_PASSWORD_LENGTH:  
    return false,"password must be 8+ characters."
return true"success"

def main():
print("---Account creation system---")
user= input("enter username":)
pwd("enter password":)

#Buisness Logic
is_valid, message=validate_user_input(user,pwd)

if is _valid:
  hashed_pwd=hash_paswword(pwd)
  print(f"user{user}created successfully!")
  print(f"Stored hash:{hashed_pwd}")
 else:
  print(f"error:{message}")

#---Execution---
if__name__=="__main__":
main()#Line45
