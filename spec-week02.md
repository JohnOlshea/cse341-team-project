# Books API Week 02 Spec - Version 1

## Feature 1: Book CRUD Operations and Author References

### Goal
Update the existing Week 01 book API so book documents include a reference to an author and the API supports all CRUD operations for books. Every book route must be documented and testable in Swagger.

### Data Model
Book documents will be stored in the `books` collection.

Required book fields:
- `id`: string, required, custom id such as `b1`
- `authorId`: string, required, references the `id` field of an author document
- `title`: string, required
- `publicationDate`: string, required

Books will continue to use custom string ids instead of MongoDB `_id` values for route parameters.

### Relationship to Authors
Each book will identify its author with an `authorId` field. The value of `authorId` must match the custom `id` value of an existing author document.

When creating or updating a book, the API should reject the request with a `400` status code if the submitted `authorId` does not match an existing author.

### Routes

#### GET /books
Purpose: Return all books.
Success: `200` with an array of book objects.
Errors: `500` if an unexpected server or database error occurs.

#### GET /books/:id
Purpose: Return one book by its custom id.
Success: `200` with the matching book object.
Errors: `404` if no book exists with that id; `500` if an unexpected server or database error occurs.

#### POST /books
Purpose: Create a new book.
Request body:
    {
      "id": "b4",
      "authorId": "a1",
      "title": "Example Book Title",
      "publicationDate": "2026-01-15"
    }
Success: `201` with the newly created book object.
Errors: `400` if a required field is missing; `400` if the `id` already exists; `400` if the `authorId` does not match an existing author; `500` if an unexpected server or database error occurs.

#### PUT /books/:id
Purpose: Update an existing book.
Request body:
    {
      "authorId": "a2",
      "title": "Updated Book Title",
      "publicationDate": "2026-02-20"
    }
Success: `200` with the updated book object.
Errors: `400` if a required field is missing; `400` if the `authorId` does not match an existing author; `404` if no book exists with that id; `500` if an unexpected server or database error occurs.

#### DELETE /books/:id
Purpose: Delete an existing book.
Success: `204` with no response body.
Errors: `404` if no book exists with that id; `500` if an unexpected server or database error occurs.

### Swagger Documentation
Swagger must document every book route.

### Deployment Expectations
After implementation, the book routes must work locally and from the deployed Render application. The deployed Swagger page at `/api-docs` must allow someone to test every book route from the browser.

## Feature 2: Author CRUD Operations

### Goal
Add an `authors` collection and full CRUD API for authors. Every author route must be documented and testable in Swagger. Books reference authors by `authorId`, so authors must exist before books can be created.

### Data Model
Author documents will be stored in the `authors` collection.

Required author fields:
- `id`: string, required, custom id such as `a1`
- `name`: string, required
- `birthYear`: number, required, e.g. `1980`

Authors will use custom string ids instead of MongoDB `_id` values for route parameters, same as books.

### Relationship to Books
- One author can have many books.
- One book belongs to one author via `books.authorId -> authors.id`.
- Books store only `authorId`, not the full author object and not the author name.

### Routes

#### GET /authors
Purpose: Return all authors.
Success: `200` with an array of author objects.
Errors: `500` if an unexpected server or database error occurs.

#### GET /authors/:id
Purpose: Return one author by its custom id.
Success: `200` with the matching author object.
Errors: `404` if no author exists with that id; `500` if an unexpected server or database error occurs.

#### POST /authors
Purpose: Create a new author.
Request body:
    {
      "id": "a4",
      "name": "Example Author",
      "birthYear": 1980
    }
Success: `201` with the newly created author object.
Errors: `400` if a required field is missing; `400` if the `id` already exists; `500` if an unexpected server or database error occurs.

#### PUT /authors/:id
Purpose: Update an existing author.
Request body:
    {
      "name": "Updated Author",
      "birthYear": 1981
    }
Success: `200` with the updated author object.
Errors: `400` if a required field is missing; `404` if no author exists with that id; `500` if an unexpected server or database error occurs.

#### DELETE /authors/:id
Purpose: Delete an existing author.
Success: `204` with no response body.
Errors: `404` if no author exists with that id; `409` if the author still has books; `500` if an unexpected server or database error occurs.

### Swagger Documentation
Swagger must document every author route, including `requestBody` for POST and PUT.

### Deployment Expectations
After implementation, the author routes must work locally and from the deployed Render application. The deployed Swagger page at `/api-docs` must allow someone to test every author route from the browser.

---

# Books API Week 02 Spec - Version 2

## Changes from Version 1 after evaluation
1. **Bug fixed:** Version 1 did not say what type `birthYear` is. Version 2: `birthYear` must be a number.
2. **Bug fixed:** PUT does NOT change `id`. The `id` in the URL is the identity. PUT body for books is only `authorId`, `title`, `publicationDate`. PUT body for authors is only `name`, `birthYear`.
3. **Security:** Never return raw database errors to the client. All `500` responses return a safe generic message only.
4. **Efficiency:** Use `findOne({ id })` for single lookups. Check `authorHasBooks` with `countDocuments({ authorId })` instead of loading all books.
5. **Clarity:** DELETE success is `204` with no body. DELETE author with books is `409`, not `400` or `500`.
6. **Clarity:** POST returns the created object with `201`.

## Final implementation checklist
- [ ] Authors: GET all, GET one, POST, PUT, DELETE, 409 on delete-with-books
- [ ] Books: GET all, GET one, POST, PUT, DELETE, validate `authorId`
- [ ] Swagger for all 10 routes
- [ ] `npm run swagger`, `npm run lint` pass
- [ ] Local + Render `/api-docs` tested