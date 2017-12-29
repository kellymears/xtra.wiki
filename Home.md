# relational modeling with mongoose

https://alexzywiak.github.io/best-of-both-worlds-modelling-relational-data-with-mongoose/index.html

# hashing passwords

https://stackoverflow.com/questions/27764524/find-if-object-is-changed-in-pre-save-hook-mongoose
https://www.npmjs.com/package/bcrypt#to-hash-a-password

```
bcrypt.genSalt(13, (saltError, salt) => {
if (saltError) {
console.error(saltError);
throw new Error(saltError);
}
bcrypt.hash(userInstance.password, salt, (hashError, hashedPassword) => {
if (hashError) {
console.error(hashError);
throw new Error(hashError);
}
userInstance.password = hashedPassword;
return resolve();
});
});
```

# react injection

https://medium.com/dailyjs/exploiting-script-injection-flaws-in-reactjs-883fb1fe36c1

# nodemon

restart node app on change automagically

# morgan

express logging

# eslint

linting

# async await
http://thecodebarbarian.com/using-async-await-with-mocha-express-and-mongoose.html

# redux + normalize

https://github.com/paularmstrong/normalizr