# getPagesByTerm

Returns a list of pages associated with the given term id.

## Usage

This Snippet is used to show all pages that have been associated with the given term_id.  Commonly,
this Snippet would be placed on the Term pages themselves (or in the template used by the term pages).

Used on a Term page:

    [[getPagesByTerm]]

Specify a summary of a specific term:

    [[getPagesByTerm? &term_id=`123`]]
    
Specify a custom format:

    [[getPagesByTerm? 
        &innerTpl=`<li><a href="[[~[[+Page.id]]]]">[[+Page.pagetitle]]</a></li>`
    ]]

Show a message if no matches:

    [[getPagesByTerm:empty=`Sorry, no matches`? &term_id=`123`]]

### Parameters

* **outerTpl** Format the Outer Wrapper of List using a Chunk or a formatting string. (Optional).  Default: `<ul>[[+content]]</ul>`
* **innerTpl** Format the Inner Item of List using a Chunk or a formatting string.  Default: `<li><a href="[[~[[+Page.id]]]]">[[+Page.pagetitle]]</a></li></li>`
* **term_id** Page id of the term (optional: defaults to the current page id)
* **classname** (optional: default PageTerm)
* **debug** (optional: if set, will output debugging info including raw SQL query and parameter list)
* **limit** Limit the result
 
Note that the innerTpl placeholders use a prefix of `Page.` -- this is a by-product of the underlying SQL join
that joins from the PageTerms to the Page.