# Migrate to grow 1.0.0

A few changes need to be made to support the new grow, version 1.0.0 or greater:

* Switch from the fileset preprocessor to the new-style extension:

    Old way:
    ```yaml
    extensions:
      preprocessors:
      - extensions.fileset.grow.ext.FilesetPreprocessor
    ```

    New way:
    ```yaml
    ext:
    - extensions.fileset.grow.ext.FilesetExtension
    ```

* Remove the old preprocessor:

    ```yaml
    preprocessors:
    # remove this line below:
    - kind: fileset
    ```