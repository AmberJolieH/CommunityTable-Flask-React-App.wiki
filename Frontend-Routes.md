User-facing routes

-'/' -- landing page
='/login' --login
-'/signup' -- signup
-'/categories' -- list of resource categories
-'/categories/:category' -- list of resources in a category
-'/resources/:id' -- specific resource detail

-'/api/auth/login' -- login
-'/api/auth/signup' -- signup
-'/api/resources' -- add a resource

## `/login`

Log In Page
- [`/login`]

## `/signup`

Registration page
- [`/signup`]


## `/` Splash Page

Home page rendered whether user is logged in our not.
Main component is the map component that shows all resources available
- [`/`]

## '/resources'

List of resource categories which will link to a list of all resources in a particular category.
-[`/resources`]

## '/categories/:categoryId'
List of resources filtered by category parameter.
-[`/categories/:categoryId`]

## '/resources/:id'
Detail about a specific resource
-[`/resources/:id`]

