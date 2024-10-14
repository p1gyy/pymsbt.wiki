This file contains various classes that are used by the MSBTFile class. These classes represent parts of the MSBT file.

**MSBTHeader**:
* `magic: the MSBT file magic, "MsgStdBn"`
* `byte_order: the byte order of the msbt file, in binary.`
* `version: the MSBT file version that was set by Nintendo`
* `section_count: The amount of sections present in the file, such as TXT2 and LBL1`

**MSBTSection**:
* `encoded_signature: the signature of the section, ie LBL1 or TXT2, in binary`
* `signature: the signature, decoded into ascii (plain text)`
* `bytes: if the section is not supported by pymsbt, it's bytes are stored in this variable, to be used later for writing.`

**LBL1Section**:
* `magic: LBL1`
* `offset_count: the amount of offsets in the section, which is the same amount of labels.`
* `offset_table: A table of the offsets in the section, which are the offsets relative to the start of the section to where the labels are found in the file.`
* `labels: a list of MSBTLabel objects that represent the section's labels.`

**TXT2Section**:
* `magic: TXT2`
* `offset_count: the amount of offsets in the section, which is the same amount of texts.`
* `offset_table: A table of the offsets in the section, which are the offsets relative to the start of the section to where the textsare found in the file.`
* `labels: a list of lists of TextComponent objects that represent the section's texts.`

**MSBTLabel**:
* `data: The label data in plain text`
* `length: The length of the label`
* `string_index: The index to which the label corresponds to a text`

**TextComponent**: (MSBT texts are represented as a list of TextComponents that make up the text, which could represent strings or TextCommands)`
* `type: A string that is either 'text' or 'command'`
* `data: Either a TextCommand object if type is command, or a string if type is text.`

**TextCommand**:
* `magic: 0xe or 0xf if it's a data-less tag`
* `group: The command's group, numerical value`
* `type: The command's type, numerical value`
* `data_size: The size of the command's data, numerical value`
* `data: A hex string that represents the command's data, or None, if the command doesn't contain data.`