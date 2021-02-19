User-facing routes

-'/' -- landing page
='/login' --login
-'/signup' -- signup
-'/categories' -- list of resource categories
-'/categories/:category' -- list of resources in a category
-'/resources/:id' -- specific resource detail

-'/api/auth/login' -- login
-'/api/auth/signup' -- signup

## `/login`

Log In Page

### Routes Used

- [`GET /login`]
- [`POST /api/auth/login`]

## `/signup`

Registration page

### Routes Used

- [`GET /signup`]
- [`POST /api/auth/signup`]

## `/`

Authentication required to claim

Navigation bar, map of resources, recent resources, search bar

-----------------------------------

### API Routes Used

- [`GET /api/chirps`](./API-Documentation#retrieve-all-chirps)
- [`POST /api/chirps`](./API-Documentation#create-a-chirp)
- [`POST /api/chirps/:id/likes`](./API-Documentation#like-a-chirp)
- [`DELETE /api/chirps/:id/likes`](./API-Documentation#unlike-a-chirp)
- [`PUT /api/chirps/:id`](./API-Documentation#edit-a-chirp)
- [`DELETE /api/chirps/:id`](./API-Documentation#delete-a-chirp)

## `/chirps/:id`

Authentication required to access

Navigation bar, details for specified chirp, chirp edit form, chirp
delete button, chirp like/unlike button

### API Routes Used

- [`GET /api/chirps`](./API-Documentation#retrieve-a-single-chirp)
- [`POST /api/chirps/:id/likes`](./API-Documentation#like-a-chirp)
- [`DELETE /api/chirps/:id/likes`](./API-Documentation#unlike-a-chirp)
- [`PUT /api/chirps/:id`](./API-Documentation#edit-a-chirp)
- [`DELETE /api/chirps/:id`](./API-Documentation#delete-a-chirp)
