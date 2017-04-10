**Quantifiers** can be added to certain TMC events, supplementing them with information such as the expected delay, temperatures or queue length. They can be 5-bit values (label 4) or 8-bit values (label 5).

The event table specifies where a quantifier can be used, what its type is and where it appears in the message. The quantifier type determines its length in bits, the unit used for the value and how numbers are encoded. Multiple quantifiers are not possible.

Similar constructs exist for speed limits (label 3) or the length of route affected (label 2). However, unlike regular quantifiers, they can be attached to any event, including events with multiple quantifiers. These are always 5-bit values.