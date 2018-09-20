Web Services offers a persistent linking URI scheme which links standard and local ID numbers to the original record in our primary discovery interface:

## Examples

Target: `fulldisplay` record
- http://library.nyu.edu/persistent/lcn/nyu_aleph000723081?institution=nyu

  **Note**: `nyu_aleph` can be excluded, and the linker will automatically prepend it to `lcn` identifiers that are completely numeric. E.g. http://library.nyu.edu/persistent/lcn/000723081?institution=nyu

Target: `mode=advanced` search query
- http://library.nyu.edu/persistent/oclc/51769109?institution=ns
- http://library.nyu.edu/persistent/isbn/0810844915?institution=cu
- http://library.nyu.edu/persistent/issn/1077-7032?institution=nyu

### Deprecated syntax:

- http://library.nyu.edu/persistent/?institution=nyu&lcn=000723081
- http://library.nyu.edu/persistent/?institution=ns&oclc=51769109

### Parameters

- Number format: The API accepts the following standard numbers: OCLC, ISSN, ISBN. It also accepts the LCN (Local Control Number) of the record in Primo. The format of number being sent to the API is specified as the second URI path component after the script root /persistent.

- ID Number: The ID number is specified as the last URI path component, following the number format.

- Institution: The institution is given as a query string parameter (case-insensitive). If none is listed, it will default to NYU.

This structure will always link to the record as long as the underlying system can identify it by the ID provided.
