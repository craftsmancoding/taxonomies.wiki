# getPageTerms

Returns a list of terms the given page is using.  This is similar to [[getTagCloud]], but it does not include a count.

## Usage

Commonly, this Snippet would be placed either on the page that is being classified by Taxonomy Terms, or on the Template
used by that page.

    [[getPageTerms]]

### Parameters

* **outerTpl** Format the Outer Wrapper of List using a Chunk or a formatting string (Optional)
* **innerTpl** Format the Inner Item of List using a Chunk or a formatting string.
* **page_id** get terms for this specific page. Default: the current page.
* **taxonomy_id** limit terms to only this taxonomy
* **limit** Limit the result, default to 10 : setting it to 0 will show all