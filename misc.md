1. svm -> determine sit/stand

2. compute angle, and see if head pitch or body twist based on the condition from papers


-------

Above are per-point detection.



- series detection
  - to avoid noise
  - see if there is stand or sit, how many head pitch and body twistes


- if there is stand, assume user take a break
    - if user sits, and based on the number of head pitches and body twists, give a score based on rules we define.


- update the database

- update the memory cache about today avg_score


- if there is any error, return request with error

- finish the request.




----

on the client, if the user is absent, then no post.





