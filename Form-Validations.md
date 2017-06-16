## Wishlist

- Whole forms are validatable
- Single fields/subsets are validatable
- Change of one field can invalidate other fields (password confirm)
- Validations can run asynchronously (check for available username)
- Predefined validations (min-length, presence, ...)
- Additional application/form specific validations (availability check)

### Conclusions

- Fields must register at a validation service
- Validation service needs access to all field values