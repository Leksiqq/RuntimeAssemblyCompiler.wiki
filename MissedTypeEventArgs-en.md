# Class MissedTypeEventArgs
Event handler argument for [Project](Project-en).MissedType.
### Properties

- `public string MissedTypeName { get; }` - the name of the type not found, as it appeared in the source file (usually without a namespace).
- `public Project Project { get; }` - the project in which this error occurred.
- `public Assembly? Assembly { get; set; }` is a property to which the subscriber can assign the corresponding assembly.

**Previously:** ([OutputType](OutputType-en)) **Start:** ([Overview](Overview)) **Next:** ([MissedTypeEventHandler](MissedTypeEventHandler-en))