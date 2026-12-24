# Ruby / Rails testing

- Profile before changing anything (`rspec --profile`), and remove repeated setup before reaching for parallelism or faster hardware.
- Run each example in a transaction that is rolled back. Use truncation or deletion only for specs that need it, such as browser specs whose server uses its own connection.
- Build data that a group of examples only reads once for the group, not once per example.
- Keep factories cheap: build only the associations an example needs.
- Use browser specs only for flows that need JavaScript; cover the rest with model, component and request specs.
