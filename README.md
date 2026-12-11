# EDIFACT PO Changer

A standalone browser tool for changing purchase order numbers and interchange control numbers in EDIFACT payloads.

## Use

1. Download `edifact-po-changer.html` and open it in your browser.
2. Paste an EDIFACT payload. The tool counts the purchase orders and generates replacement numbers.
3. Use each row's **Change** checkbox to choose which numbers to replace. Purchase order numbers are selected by default; interchange control numbers are optional.
4. Regenerate numbers or enter your own values, then click **Copy output**.

## Features

- Changes the document number in each BGM segment.
- Updates the interchange control reference in UNB and UNZ together.
- Reads UNA separators and respects EDIFACT release characters.
- Preserves all content outside the selected number fields, including whitespace and line endings.
- Generates random numbers with the original width and leading-zero padding, with an option to retain a prefix.
- Allows manually entered duplicate numbers with a warning; empty replacement values block copying.
- Verifies that only the selected fields changed before allowing copying.

No installation, server, or dependencies are required. Payload processing happens locally in the browser tab.
