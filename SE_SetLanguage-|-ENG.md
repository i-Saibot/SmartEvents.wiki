Sets the language for plugin messages.

```pawn
native bool:SE_SetLanguage(const lang[]);
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `lang` | `string` | Language code |

## Supported languages

| Code | Language |
|------|----------|
| `"en"` | English |
| `"ru"` | Russian |
| `"uk"` | Ukrainian |
| `"by"` | Belarusian |
| `"pt"` | Portuguese |
| `"es"` | Spanish |

## Returns

| Value | Description |
|-------|-------------|
| `true` | Language set successfully |
| `false` | Unknown language code |

## Example

```pawn
public OnGameModeInit()
{
    SE_SetLanguage("en");
}
```