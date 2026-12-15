# Registration Checklist

Use this to check a request before filing it, or to review one. It summarises [RFC 8615](https://www.rfc-editor.org/rfc/rfc8615.html) and the [README](README.md); where they differ, they take precedence. Section numbers are from RFC 8615.

## The Request

* [ ] Gives a URI suffix, change controller and specification document (§3.1). For Standards Track RFCs, the change controller is "IETF".
* [ ] The suffix isn't already registered.
* [ ] For a change, the requester's relationship to the original registrant supports it.

## The Name

* [ ] Is a valid `segment-nz`, so it has no "/" (§3).
* [ ] Is precise enough for the application, and doesn't squat on a generic term (§3).
* [ ] Unless a [recognised standards organisation](https://www.iana.org/assignments/iesg-recognized-organizations/iesg-recognized-organizations.xhtml#organizations) is asking, it isn't:
  * a single common word, bare or with a suffix
  * different from an existing registration only by suffix (unless they're compatible)
  * extremely short
  * prefixed with `ai`, `agent` or similar
  * misleading (e.g., another organisation's name, or "standard" without that status)
* [ ] Isn't one of several related names where one, with structure under it, would do.

## The Specification

* [ ] Is public and stable.
* [ ] Comes from a publisher with a reasonable plan for keeping it stable. Recognised standards bodies are preferred.
* [ ] Isn't on a single-purpose Web site or GitHub repository without significant deployment or community buy-in. A single-owner GitHub repository doesn't qualify.
* [ ] Defines the value *as a well-known URI*.
* [ ] Defines the format and media type(s), and the URI schemes ("http" and "https" if none are named) (§3).
* [ ] Specifies any non-default port (§3).
* [ ] Says how to find the hostname, and what the information applies to (§3).
* [ ] Considers security (§4).

## Timing and Status

* [ ] The document is at the right stage:
  * IETF Internet-Draft: around Working Group or IETF Last Call, or earlier if unsure about using well-known URIs
  * Independent Submission: the ISE has accepted it onto the stream
  * Other standards body: provisional before it's final, or early allocation if it's a recognised SDO
  * Anyone else: the document is public (anticipatory requests may be refused or delayed)
* [ ] The status is right. "permanent" is for Standards Track RFCs, other open standards, and values found to be in use after consulting the community. Everything else is "provisional" (§3.1).

## Third-Party Registrations

* [ ] The value is widely deployed and unlikely to be registered in a timely way otherwise. The other requirements still apply, including a specification (§3.1).

## Existing Entries

* A provisional entry that isn't in use can be removed, after consulting the community.
* A provisional entry can become permanent, based on how widely it's used, after consulting the community.
* Values no longer in use are "obsoleted"; those whose use isn't recommended are "deprecated".

"The community" means those responsible for the URI scheme(s), usually on the relevant Working Group list(s) or art@ietf.org.
