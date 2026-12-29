# DTOs and codecs reference

How OPC UA Structure DataTypes become PHP `readonly class` DTOs, and how their binary codecs decode and encode them.

## Generator output for a Structure

For every non-abstract structure the generator emits two files. Only `Types/` and `Codecs/` exist: there is no `DataTypes/` directory or namespace.

**The DTO**, `src/<Spec>/Types/<Name>.php`:

```php
namespace PhpOpcua\Nodeset\AMB\Types;

use PhpOpcua\Client\Types\LocalizedText;
use PhpOpcua\Client\Types\NodeId;

readonly class NameNodeIdDataType
{
    public function __construct(
        public LocalizedText $Name,
        public NodeId $NodeId,
    ) {
    }
}
```

**The binary codec**, `src/<Spec>/Codecs/<Name>Codec.php`:

```php
namespace PhpOpcua\Nodeset\AMB\Codecs;

class NameNodeIdDataTypeCodec implements ExtensionObjectCodec
{
    public function decode(BinaryDecoder $decoder): NameNodeIdDataType
    {
        return new NameNodeIdDataType(
            $decoder->readLocalizedText(),
            $decoder->readNodeId(),
        );
    }

    public function encode(BinaryEncoder $encoder, mixed $value): void
    {
        $encoder->writeLocalizedText($value->Name);
        $encoder->writeNodeId($value->NodeId);
    }
}
```

225 DTOs and 225 codecs, one codec per DTO.

## Property conventions

- **Public readonly properties**, no getters.
- **Names are those of the specification** (`PascalCase`), not camelCase. A name that starts with a digit, or `this`, is prefixed with `_`.
- **Inherited fields come first**, in the order of the type hierarchy.
- **Optional fields are nullable and must be passed**: there is no default value outside unions.
- **String, ByteString and DateTime are nullable** even when they are not optional, because OPC UA allows null for them.
- **Enum fields are typed `Enums\X|int`**: a value that the enum does not list stays an `int`.
- **Fields whose type is another structure hold its DTO.** A structure that belongs to another specification is generated again in the namespace of this one.
- **Fields that accept subtypes, or whose type is abstract, hold an `ExtensionObject`**; `BaseDataType`, `Number`, `Integer` and `UInteger` fields hold a `Variant`.
- **Arrays** are typed as `array`.

## Unions

All the properties of a union are nullable with default `null`, plus `?int $SwitchField`: the 1-based position of the field that is set, `0` when the union is empty. Decoding always fills it. When building a union, pass only the field to set; pass `SwitchField` too only when that field holds `null`.

## How auto-decode works

`loadGeneratedTypes(new <Spec>Registrar())` registers every codec in the `ExtensionObjectRepository` of the client under the NodeId of the **binary encoding**, which is the `typeId` that servers send. It is not the NodeId of the DataType.

```php
$value = $client->read('ns=2;s=Asset/RootCause')->getValue();
if ($value instanceof \PhpOpcua\Client\Types\ExtensionObject) {
    throw new \LogicException("No codec for {$value->typeId}");
}
```

When a registrar is loaded and the value is still an `ExtensionObject`, the server most likely uses other namespace indexes. Pass its namespace array to the registrar; see `REGISTRARS.md`.

## Writing a DTO

`write()` does not accept a DTO. Encode it with its codec and write an `ExtensionObject`:

```php
use PhpOpcua\Client\Encoding\BinaryEncoder;
use PhpOpcua\Client\Types\ExtensionObject;
use PhpOpcua\Client\Types\LocalizedText;
use PhpOpcua\Client\Types\NodeId;
use PhpOpcua\Nodeset\AMB\Codecs\NameNodeIdDataTypeCodec;
use PhpOpcua\Nodeset\AMB\Types\NameNodeIdDataType;

$encoder = new BinaryEncoder();
(new NameNodeIdDataTypeCodec())->encode($encoder, new NameNodeIdDataType(
    Name: new LocalizedText('en', 'Cooling Pump 1'),
    NodeId: NodeId::numeric(2, 1042),
));

// 5012 is the binary encoding of NameNodeIdDataType; use the namespace index of the server.
$client->write('ns=2;s=Asset/Name', new ExtensionObject(NodeId::numeric(2, 5012), 1, $encoder->getBuffer()));
```

## What is not decoded

- **Abstract structures**: they have no codec; servers send a concrete subtype.
- **Option sets based on an integer** are returned as `int`. The generated enum lists the bits.
- **XML-encoded values** (`encoding = 2`).

## Wire / IPC compatibility

The DTOs do **not** implement `WireSerializable`. The core's `WireTypeRegistry` refuses them, so they cannot go through the PSR-16 cache codec or the IPC of `opcua-session-manager` as they are. Map them to your own type first.

## Adding fields to a generated DTO

Do not edit the file. Update `UA-Nodeset/` and run `php generate.php`, or run `opcua-cli generate:nodeset <vendor.NodeSet2.xml>` into a namespace of your application.

## Checking whether a codec is loaded

```php
$client->getExtensionObjectRepository()->has(NodeId::parse('ns=2;i=5012')); // bool
```
