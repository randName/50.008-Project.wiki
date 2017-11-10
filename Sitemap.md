    ├── /                         - main   (8)
    ├── /login                    - login  (1)
    ├── /logout                   - logout (1)
    ├── /item
    │   ├── /search               - [GET, POST] search       (8) *****
    │   ├── /feedback             - [POST] feedback on item  (6) **
    │   ├── /rate                 - [POST] rate a feedback   (7) ** 
    │   └── /<item_id:int>        - [GET] item details       (8) *
    │       ├── /feedbacks        - [GET] feedback on item   (9) **
    │       └── /recommendations  - [GET] recommended items (10) ***
    ├── /user
    │   ├── /                     - user record              (3)
    │   ├── /info                 - [GET] user details      (3a) *
    │   ├── /orders               - [GET] user orders       (3b) *
    │   ├── /feedbacks            - [GET] user feedbacks    (3c) *
    │   ├── /ratings              - [GET] user ratings      (3d) **
    │   └── /register             - [GET, POST] registration (1)
    ├── /order
    │   ├── /submit               - [POST] submit order      (2) ***
    │   └── /<order_id:int>       - [GET] order details     (3b) **
    └── /admin
        ├── /                     - admin interface (4, 5, 11)
        ├── /stock                - [POST] update inventory stock  (5) **
        ├── new
        │   ├── /item             - [POST] create new item         (4) **
        │   └── /entity           - [POST] create new entity       (4) **
        └── stats
            ├── /item             - [GET] most popular items     (11a) **
            ├── /creator          - [GET] most popular creators  (11b) ***
            └── /company          - [GET] most popular companies (11c) ***