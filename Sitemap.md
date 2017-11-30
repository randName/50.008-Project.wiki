    ├── /                         - main   (8)
    ├── /login                    - login  (1)
    ├── /logout                   - logout (1)
    ├── /item/<item_id>           - [GET] item details       (8)
    ├── /search                   - [GET] search             (8)
    ├── /feedback/<item_id>       - [GET] feedback of item   (9)
    │                             - [POST] feedback on item  (6)
    ├── /rate/<item_id>/<user_id> - [POST] rate a feedback   (7)
    ├── /recommends               - [GET] recommended items (10)
    ├── /user
    │   ├── /                     - user record              (3)
    │   ├── /info                 - [GET] user details      (3a) *
    │   ├── /orders               - [GET] user orders       (3b) *
    │   ├── /feedbacks            - [GET] user feedbacks    (3c) *
    │   ├── /ratings              - [GET] user ratings      (3d) **
    │   └── /register             - [GET, POST] registration (1)
    ├── /order
    │   ├── /submit               - [POST] submit order      (2) ***
    │   └── /<order_id:int>       - [GET] order details     (3b)
    └── /admin
        ├── /                     - admin interface (4, 5, 11)
        ├── /stock                - [POST] update inventory stock  (5) **
        |                         - [GET] list inventory stock     (4) **
        ├── /new                  - [POST] create new item         (4) **
        └── /stats
            ├── /item             - [GET] most popular items     (11a) **
            ├── /creator          - [GET] most popular creators  (11b) ***
            └── /company          - [GET] most popular companies (11c) ***