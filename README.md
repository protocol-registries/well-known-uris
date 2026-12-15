# Well Known URI Registration Requests

This repository's issues list manages requests to add and change entries in the [well-known URI IANA registry](https://www.iana.org/assignments/well-known-uris/). Please note our [contribution terms](.github/CONTRIBUTING.md).

Your [Expert](https://tools.ietf.org/html/rfc8126#section-5) is currently [@mnot](https://github.com/mnot).

## When to Register

Registration is _not_ a way to propose something for standardisation; we **strongly** recommend engaging with a broader community (e.g., through the IETF [DISPATCH](https://wiki.ietf.org/en/group/dispatch) process or the W3C [Incubation](https://www.w3.org/guide/incubation.html) process before registration.

In general, it's appropriate to request registration when your document is stable and ready for wider review. The relevant stage depends on the type of document:

* If your reference is an IETF Internet-Draft, the normal time to request registration is around the same time you request other reviews; e.g., Working Group Last Call or IETF Last Call. If you are unsure about your use of well-known URIs, request registration earlier. Note that if you do not request registration here, IANA will do so as part of their process. 

* If your reference is an Independent Submission Internet-Draft, request registration _after_ the ISE accepts your document onto the stream. 

* If your reference is in another standards body, a provisional registration can be made before the document is finalised, becoming permanent once it is published (if appropriate). If the body is a 
[recognised SDO](https://www.iana.org/assignments/iesg-recognized-organizations/iesg-recognized-organizations.xhtml#organizations), you can request early allocation of a permanent registration instead.

* If your reference is from an Open Source project, community group or commercial entity, a request can be made once your document becomes public, but anticipatory requests are discouraged, and may be refused or delayed.

## Making a Registration Request

Before you file, check your request against the [registration checklist](CHECKLIST.md).

To request registration of a new well-known URI (or a change to an existing one), you can:

* [File an issue](https://github.com/protocol-registries/well-known-uris/issues/new/choose) (preferred), or
* Send e-mail to [the mailing list](https://www.ietf.org/mailman/listinfo/wellknown-uri-review).

See [RFC 8615](https://www.rfc-editor.org/rfc/rfc8615.html) for more information about well-known URIs; in particular, the [requirements for registration](https://www.rfc-editor.org/rfc/rfc8615.html#section-3.1).

Once approved, your request will be incorporated into the IANA registry, whereupon it will be officially registered.

### Choosing a Name

Per [RFC 8615](https://www.rfc-editor.org/rfc/rfc8615.html#section-3), "Registered names for a specific application SHOULD be correspondingly precise; "squatting" on generic terms is not encouraged." Therefore, a request to register a common name that has not seen broad community discussion and support is likely to result in a recommendation to either choose a more specific name (e.g., with a prefix identifying the registering organisation) or to engage in a community discussion first.

Examples of requests for names that are likely to be rejected (unless made by a recognised standards organisation) include:

* A single common word, either bare or with a suffix (e.g., `communicate.txt`).
* A name that only differs with an existing registration by suffix, unless they are compatible (e.g., `foo.txt` and `foo.json` for different purposes).
* An extremely short name, with or without suffix (e.g., `abc.json`).
* Names beginning with `ai`, `agent`, or similar terms, due to the broad interest in these concepts.
* Names that might mislead readers (e.g., a name used by another organisation, or a name incorporating `standard` when it does not have that status).

If you intend to register several well-known URIs, consider registering a single value and using structure under that. For example, instead of `example-foo-bar.json` and `example-foo-baz.json`, consider registering just `example-foo`, and using `example-foo/bar.json` and `example-foo/baz.json`. Remember, you control the entire name space under your value - use it!

### Choosing the Right Status

Values defined by standards-defined specifications will have a status of "permanent"; most others will have a status of "provisional." See the [guidance](https://www.rfc-editor.org/rfc/rfc8615.html#section-3.1) for details. Note that we use [this list](https://www.iana.org/assignments/iesg-recognized-organizations/iesg-recognized-organizations.xhtml#organizations) to determine what is a recognised standards organisation.

As per [IANA guidelines](https://www.rfc-editor.org/rfc/rfc8126.html#section-9.6), values that are no longer in use should be marked as "obsoleted", and those whose use is not recommended should have a status of "deprecated". 

### Suitable Specification References

This registry requires a stable reference for a specification document. Publication by a recognised open standards body is preferred. Publication by an established Open Source project (a community committed to ongoing support), or by a community or commercial organisation, is also accepted.

A reference is stable when a given version of the document stays available at its URL, the content at that URL doesn't change in ways that affect implementers (editorial fixes aside), and the publisher has a reasonable plan to keep it that way. Changes appear as a new version at a new URL.

References maintained by a single person, such as a personal site or a repository with one maintainer, are not eligible unless they demonstrate significant deployment and/or community buy-in. Please say who maintains the reference.

The specification document must define the registered value as a well-known URI. Requests to register terms specified for other purposes will be rejected.



