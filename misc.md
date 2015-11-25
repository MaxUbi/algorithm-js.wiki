1. svm -> determine sit/stand, **per-point**

2. compute angle, and see if head pitch or body twist based on the condition from papers **per-point**




3. series detection
  - to avoid noise
  - see if there is stand or sit, how many head pitch and body twistes


4. if there is stand, assume user take a break
    - if user sits, and based on the number of head pitches and body twists, give a score based on rules we define.



5. update the database

6. update the memory cache about today avg_score


7. if there is any error, return request with error

8. finish the request.




----

on the client, if the user is absent, then no post.





