# getTagCloud

Returns a list of terms and count how many pages are in each one.  Similar to [[getPageTerm]] but this includes a page count.

## Usage

### Parameters

* **outerTpl** Format the Outer Wrapper of List (Optional)
* **innerTpl** Format the Inner Item of List
* **limit** Limit the result, default to 10 : setting it to 0 will show all
* **includeEmpty** include all terms (disregard if it's assigned to certain page)
 