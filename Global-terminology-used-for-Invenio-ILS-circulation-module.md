[< Home page of the wiki](https://github.com/inveniosoftware/invenio-circulation/wiki)

# Bibliographic entities

* "document": the core bibliographic description, bringing together various items. The equivalent of the LRM manifestation (1, p. 25).
* "item": a physical or electronic copy of a document. For a domain specific definition, see (1, p. 27).

There are other bibliographic entities, such as "person" or "place", but they are not described here, as they have no impact on the circulation features.

# Users

* "patron": target end user of the system and of the library
* "librarian": professional user of the system
* "admin": user able to perform any action in the system
* "user": global name for any user of the system (librarian, patron or admin)

# Circulation

* "loan": relation between one item (or document in the case of a request) and one patron, consisting of one or more of the following transactions: request, borrowing, extension, ...`
* "circulation type": static classification of an item that determine the circulation policy applying to this item (loan duration, number of allowed extension, etc.). Examples: `short_loan, standard_loan, on_site_consultation, etc.`
* "circulation state": current state of an item regarding to circulation; varies according to the circulation transactions applied to the item. Examples: `on_loan, on_shelf, in_transit, etc.`

For more specific definitions of actions in the system, see the circulation state diagram.

# Consortium model

* "organisation": group of libraries working together
* "library": library building
* "location": physical section inside of a library. Examples: `public space, reading room, store A, store B, etc.`

# References

(1) IFLA. 2017. « IFLA library reference model: a conceptual model for bibliographic information ». International Federation of Library Associations and Institutions. https://www.ifla.org/files/assets/cataloguing/frbr-lrm/ifla-lrm-august-2017_rev201712.pdf.