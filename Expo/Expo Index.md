# Expo guide

Expo checks model rules and reports each invalid property with a JSON Pointer. Most rules allow `null`; mark a value as required when the application must reject it.

Start with [Validation with Expo](Getting-Started-Expo) for package installation and your first model.

## Models and built-in rules

- [Validation models](Expo-Models): generate validation, run it explicitly, and choose required values.
- [String rules](Expo-String-Rules): check length, whitespace, and built-in formats.
- [Value rules](Expo-Value-Rules): compare against constants and reject undefined enum values.
- [Collections](Expo-Collections): constrain collection size and validate individual items.

## Application rules

- [Property comparisons](Expo-Property-Comparisons): relate values through generated comparison attributes.
- [Generated regex rules](Expo-Regex-Rules): define patterns and use their generated attributes.
- [Custom rules](Expo-Custom-Rules): share attributes or write model-specific validation methods.
- [Nested models](Expo-Nested-Models): validate child objects and collections of children.

## Validation output

- [Errors and metadata](Expo-Errors-and-Metadata): consume field failures, customize messages, and inspect rule metadata.

## ASP.NET Core integration

- [Expo validation](AspNetCore-Expo-Validation): validate bound Partie requests and return HTTP failures.
- [Expo OpenAPI](AspNetCore-Expo-OpenAPI): publish constraints in generated API documents.
