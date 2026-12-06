Thanks for providing the original and processed messages! They helped confirm why the embedded image was being detached.

Here is a patched version:

[filtaquilla-6.3.4pre3.zip](https://github.com/user-attachments/files/35935564/filtaquilla-6.3.4pre3.zip)

The first fix removed the TypeError caused by a missing `Content-Disposition` header. However, that also allowed embedded images without this optional header to pass through the attachment selection checks.

In your original message, `image001.jpg` has no `Content-Disposition`, but its parent is `multipart/related`. Its `Content-ID` also matches a `cid:` reference in the HTML body, confirming that the image is needed to display the message. The PDF is a separate attachment outside that related group.

The attached test version now preserves parts with no `Content-Disposition` when their direct parent is `multipart/related`. This should keep the embedded image intact while still detaching the PDF.

This follows the MIME structure defined by [RFC 2387 §3](https://www.rfc-editor.org/rfc/rfc2387.html#section-3): `multipart/related` groups components of a compound object that need to be processed together for proper display. [Section 4](https://www.rfc-editor.org/rfc/rfc2387.html#section-4) gives related-part processing precedence over `Content-Disposition`, and [the example in §5.2](https://www.rfc-editor.org/rfc/rfc2387.html#section-5.2) includes images referenced by Content-ID without any disposition header, matching this case. We use that structural relationship rather than treating every part with a Content-ID as inline.

Please test on a fresh copy of the original message and check that:

- The PDF is detached successfully.
- The embedded image stays in the message and still displays correctly after switching folders or reopening the message.
- Running the filter again does not save additional copies of that embedded image.

---

To install version above download zip file and drag the file into Thunderbird Add-ons Manager (do not extract contents, it won't install like that)
