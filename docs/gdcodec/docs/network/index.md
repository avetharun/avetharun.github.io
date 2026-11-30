<a id="page_top"></a>
<style>
    .inline-heading {
        display: inline; /* Or inline-block if you need top/bottom padding */
        margin-right: 10px;
        border-bottom: none;
        text-decoration: none;
    }
    .note-indent {
        margin-left: 40px;
    }
    .large-hr {
        height: 5px;
        border: none;
        background-color: #333;
    }

</style>
# GDCodec / Networking using CNetPacket


<b>The CNetPacket and the PacketRegistry is a system to send UDP packets using the [Codec](https://avetharun.github.io/docs/gdcodec/docs/codecs/) system.</b><br>

<i>Note: Using the [`PacketCodecENetPeer`](#networking-class-packet-codec-e-net-peer) class as a backing for your game's networking still allows all of Godot's [High-level multiplayer](https://docs.godotengine.org/en/stable/tutorials/networking/high_level_multiplayer.html) support, such as `@rpc`</i>
<a id="classes"></a>

# Networking Classes

<b>For documentation related to [`Codecs`](https://avetharun.github.io/docs/gdcodec/docs/codecs/), go to the [Codec Documentation](https://avetharun.github.io/docs/gdcodec/docs/codecs/)

<a id="networking-class-cnetpacket"></a>

<h2 class="inline-heading">CNetPacket</h2>
<h3 class="inline-heading"><a href="#networking-class-cnetpacket--methods">Methods</a> | <a href="#networking-class-cnetpacket--fields">Fields</a> | <a href="#networking-class-cnetpacket--signals">Signals</a></h3>
<hr>
<br>

The `CNetPacket` class is the serializable wrapper around the packet networking system.
Any object you need to send to another peer (or to the server) should use this class
For a `CNetPacket` to be valid, it must have a static field named `CODEC` of type [`PacketCodecReference`](#networking-class-packetcodecreference)
<a id="networking-class-cnetpacket--methods"></a>
<h3>Methods</h3>

- `static is_valid_packet_type(packet_type: Script, throw_error:bool = false) -> bool`

    Returns whether a given `CNetPacket` is formatted correctly. For a `CNetPacket` to be formatted correctly, it must have a static field `CODEC` of type [`PacketCodecReference`](#networking-class-packetcodecreference)
<hr>

- `static get_codec(packet_type: Script) -> PacketCodecReference`

    Returns the Codec of a given `CNetPacket`
<hr>

- `handle(peer: int) -> void`

    Called when this packet has been recieved from a given peer.
<hr>

<a id="networking-class-cnetpacket--fields"></a>
<h3>Fields</h3>

- `packet_id : int`
    Represents the registered ID of this packet, using [`PacketRegistry.register`](#networking-class-packetregistry-register)
<hr>

- `@abstract static CODEC : PacketCodecReference`
    The Codec Encoder/Decoder for this packet. <br><i class="note-indent">Note: While this may not be an actual field on the [`CNetPacket`](#networking-class-cnetpacket) class, it is required for registration!</i>
<hr>
<a id="networking-class-cnetpacket--signals"></a>
<h3>Signals</h3>

- `packet_recieved(peer: int)`
    Emitted when the packet is recieved from a given peer.
<hr class="large-hr">

<a id="creating-packet-types"></a>
## Creating Packet Types

Packets are effectively just a wrapper around the [`Codec`]() class. While not mandatory, using them is recommended for this specific networking system
```gdscript
class TextPacket extends RefCounted:
	var text : String
	func _init(p_text : String) -> void:
		self.text = p_text

## Inside res://addons/gd_codec/packets.gd:

static var TEXT_PACKET : PacketCodecReference = PacketRegistry.register(
	&"packet_name", PacketCodec.new([Codec.STRING, &"text"], TextPacket)
	)
```
<a id="pre-defined-packet-types"></a>
## Pre-defined and Utility Packet Types

The [`PacketRegistry`](#networking-class-packetregistry) class contains three packet types:
- `bidi_disconnect_packet(reason:String)` : Generic reason-based disconnection packet. Sent when the peer disconnects from the server, or sent by a client when disconnecting.
    <br><i class="note-indent">Note: Using `PacketCodecENetPeer.disconnect_client` will send the client this packet before disconnecting. Can be used as a "kick" packet.</i>
- `bidi_custom_packet(data:Variant)` : Wrapper around [`Codec.VARIANT`](https://avetharun.github.io/docs/gdcodec/docs/codecs/#codec-type-variant), and [`var_to_bytes`](https://docs.godotengine.org/en/4.7/classes/class_@globalscope.html#class-globalscope-method-var-to-bytes). Sends arbitrary data to a peer.
- `bidi_custom_with_objects_packet(data:Variant)` : Wrapper around [`Codec.VARIANT_WITH_OBJECTS`](https://avetharun.github.io/docs/gdcodec/docs/codecs/#codec-type-variant), and [`var_to_bytes_with_objects`](https://docs.godotengine.org/en/4.7/classes/class_@globalscope.html#class-globalscope-method-var-to-bytes-with-objects). Sends arbitrary data to a peer, including objects.
    <br><i class="note-indent" style="color:red">Note: Disabled by default for security. Go to
    <code class="language-plaintext highlighter-rouge" style="color:red">res://addons/gd_codec/networking/registry/PacketRegistry.gd</code>
    and change
    <code class="language-plaintext highlighter-rouge" style="color:red">EmptyCNetPacket.CODEC</code>
    to
    <code class="language-plaintext highlighter-rouge" style="color:red">BiDiCustomWithObjectsPacket.CODEC</code><br><i class="note-indent" style="color:red">For most cases, you will never EVER need to use this!</i></i>

