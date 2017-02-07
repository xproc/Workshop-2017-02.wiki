# Background links:

-   Spec repo: <https://github.com/xproc/1.1-specification>
-   Online specs: <http://spec.xproc.org/>
-   Issues list: <https://github.com/xproc/1.1-specification/issues>
-   Norm’s @depends proposal:
    -   <https://github.com/xproc/1.1-specification/pull/33>
    -   <http://xpspectest.nwalsh.com/depends/head/xproc11/>
-   Norm’s proposal for issue #30:
    -   <https://github.com/xproc/1.1-specification/pull/32>
    -   <http://xpspectest.nwalsh.com/fix-30/head/xproc11/>


<a id="org98db2b0"></a>

# Agenda / Minutes


<a id="orgff74750"></a>

## Introductions

-   Present: Norm, Romain, Achim, Christophe, Matthieu, David, Geert,
    Gerrit, Martin, Henry


<a id="orgfb3b049"></a>

## New Action Items

**\*** Norm to ask Nic for feedback about the state of the community group


<a id="orgddbb2be"></a>

## Review of the agenda

**\*** Review of the test suite mechanics
**\*** What’s the status of the W3C community group?

-   Do we need to make it more present?

**\*** What version number do we use? What is “V.next”?

-   Are we going to call it “XProc”?

**\*** Development infrastructure

-   GitHub? Wiki’s provide no notifications

**\*** What are the important workflows?

-   Center of gravity of group is clearly publishing
-   Revisit “pain points” from the bottom up
-   Are database (relational or XML) interfaces important?

**\*** What’s our thinking on the “resource manager”?


<a id="orgbd5cdef"></a>

## Brief review of the previous workshop minutes

-   What about backwards compatiblity?
    -   A goal, not a requirement; should be able to write a tool
        to transform old pipelines to the new spec
    -   Do 1.1 pipelines ever have to run 1.0 steps?
-   Open question remains: are we going to try to do a “1.1” quickly
    that’s a small(ish) delta on 1.0 or are we doing something grander?


<a id="orgb10b747"></a>

## What is it called, what version is it?

-   Norm mutters on about the options a bit. 1.1, 2.0, 3.0?
-   Martin: I’d like a 2.0 version to better engage folks who 
    aren’t currently using it.
-   Achim: Then maybe we should call it 3.0?
-   Geert: I think 3.0 is a real possibility. Leaves behind the
    legacy.
-   Norm: We could also change the name.
-   Henry: No, we should keep it. It doesn’t have to carry baggage.
-   Achim: I think 3.1 makes sense; it’s using XPath 3.1 and XDM 3.1
-   Matthieu: I don’t think these have to be this closely aligned.
    What about other versions of XPath in things like Schematron.
-   Christophe: If we go to 3.x, we need to bring something new.
    If we only optimize 1.x, it won’t be “new enough”.
-   Matthieu: Wouldn’t the same be true for 2.0?
-   Henry: We have to come back to the question of what it is we’re
    naming.
-   Christophe: It’s not clear what 1.1/2.0 is. But maybe 3.0 could
    bring clarity.


<a id="orgebf9cbd"></a>

## What is it we’re building then?

-   Norm gives a potted summary of the “1.1 will be a better 1.0”;
    no, “we need a totally new 2.0”. No, the community wants a better
    1.0 (at least an XML syntax). So here we are. What do all y’all
    want?
-   Romain: I’d like two things: a better XProc 1.0, trying to fix
    the usability shortcomings. And the other would be a more ambitious
    2.0 with a compact syntax, etc.
-   Norm: I think the only certainty is you can’t have both.
-   Romain: Pragmatically then an improved XProc 1.0.
-   Achim: I agree; the compact syntax in particular has technical
    problems.
-   Henry: None of us are programming language designers; most design
    fails. There’d be real benefit to expertise in that space. We
    should stay with what we’re good at.
-   Achim: So a better XProc 1.0, is that the consensus?
-   Matthieu: I think there are things that we can do to make it
    easier to use that go a little bit beyond “an improved 1.0”.
-   Achim: The current spec drops the XML centric view.
-   Henry: There’s a spectrum between “a data flow language” on one
    hand and “a web-centric language with a first-class place for
    non-XML formats”.
-   Geert: Do we know what we want with non-XML documents? Are we
    building database migration tools? I think we all want the same:
    an occasional CSV, images, zips. As publishers, we want to work
    with XML documents. I don’t need the extreme spectrum of non-XML
    documents, it’ll be an XML workflow with the occasional non-XML
    document.
-   Henry: I think the crucial first step is to say that “here’s a JPG,
    I can route it, I can package it,” but I don’t need to have
    steps that work with it.
-   Norm: I think JSON documents are the elephant in the room.
-   Martin: Do we agree that if we want to use JSON, we have to
    represent them as XML internally?
-   Norm: Well. Maybe. That’ll always be possible, but other users
    might want more.
-   Henry: Documents have media types. But that’s not a complete answer.
    Is it just what you got off the wire, is it a serialization, or
    does it move XDM data structures around. The question then is:
    do we support anything other than documents with a media type
    and XDM instances?

Some discussion of the steps that would/could/might implement
operations on random documents.

-   Achim: What about the mapping to XDM because we use XPath
    as the expression language.
-   Norm: I think you just have decide what it means.
-   Henry: I think the minimum needed to declare victory is to
    give implementations some freedom leaving “error” as a reasonable
    alternative. We don’t need to provide *in the spec* the extension
    story.


<a id="orgcf6c3ac"></a>

### Properties of what we’re building

-   It has an XML syntax reminiscent of the XProc 1.0 syntax
-   It has a 3.1 data model
-   It uses XPath 3.x as the expression language
-   Variables/options are now allowed to be any data model instance
-   No parameter ports
-   Metadata flows through the pipes
-   Documents in the pipes have media types
-   Attribute value templates (AVT) and
    text value templates (TVT) are supported
-   Ability to import user-defined function (XSLT or XQuery)

**\*\*** Step improvements

-   SVRL output for all validation steps (a report port)
-   XML-centric step vocabulary
-   Move the eXProc.org steps into a standard step document


<a id="orgb737628"></a>

## What is it called, what version is it? (Continued)

-   Norm: Now that we have more clarity on what we’re building,
    do we know what to call it?
-   Henry: I think “XProc 3.0” is good. If we ever do the
    research project, we call it something else.

General murmers of agreement around the table.

-   Norm: “XProc 3.0” is proposed; any objections?

The “2.0” version has been burned; it’s too difficult to explain
what it means. “3.0” is a clean break and will use the XPath 3.x
expression language.


<a id="orgbaa5214"></a>

## What are the *semantics* of pipelines?

-   What are the lowest-level abstractions needed to
    describe/discuss pipelines?


<a id="org93d10bf"></a>

## Development infrastructure


<a id="orgd76a05c"></a>

## Review of the current working drafts

-   Current state of the specs


<a id="org5e05acf"></a>

## Review of open issues


<a id="orgd230000"></a>

## Proposed list of issues that warrant face-to-face time:

**\*** How to improve debugging
   **\*\*** issue 18
   **\*\*** @cx:message


<a id="org52a71fa"></a>

## Test suite mechanics


<a id="org085e206"></a>

## Next steps

DAY BREAK


<a id="orgec43417"></a>

## What’s the status of the W3C community group?


<a id="org4de966d"></a>

## Important workflows


<a id="org1a75cff"></a>

## What’s our thinking on the “resource manager”?

-   What are the *semantics* of pipelines?
    -   What are the lowest-level abstractions needed to
        describe/discuss pipelines?
-   There’s metadata flowing through the pipe on the one hand
    and a resource manager for local copies of things being
    fetched and stored. And then variables are right in the
    middle.


<a id="orgcea0b0f"></a>

## Adjourned

