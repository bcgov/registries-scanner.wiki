# Background

Accession Numbers are tied to the Government of B.C.'s record classification systems 
- Administrative Records Classification System (ARCS)
- Operational Records Classification System (ORCS)
- Common schedules
- Special schedules 

These systems and schedules determine how securely and the preservation period for a given document. 

Follow this link to learn more about [Information Schedules](https://www2.gov.bc.ca/gov/content/data/information-management/information-schedules). 

# In the Scanning Application

## Display

Accession Number values are displayed for the current working box (displayed in the Box Management section) and the active document record (shown in the Document Record section). Although documents of the same type are stored together there are instances where documents are incorrectly filed or indexed. Highlighting when these values differ  allows users to rectify the issue before saving the document. 
If no Accession Number is set for a Document Record at the time of scanning when the user saves the document it inherits the Accession Number from the current working box. 

## Creating 

New Accession Numbers are created when a user selects the "Open Box" button on the Box Management form. The form will auto-populate the next Accession Number in sequence from the current working box (same Sequence and Schedule values and an incremented Box number). There is no other place in the scanning application that created new Accession Numbers. 

# Composition

## Overview

Each Accession Number is made of three parts the [Sequence Number](#sequence-number), the [Schedule Number](#Schedule-Number), and the [Box Number](#Box-Number). Each component is explained in greater detail below. An Accession Number is unique to a specific physical box used to archive document records. Ensuring the Accession Number is set correctly in the Scanning Application will help archivists and any staff member that may have to search for a copy of the document record. 

## Sequence and Schedule Numbers

The sequence and schedule numbers are grouped together here because (as it stands currently) each Schedule has a set Sequence value, further; each Schedule number is tied to a particular document class and owner type. New document types can be added, but that is an infrequent practice. DRS API documentation on [document summary](https://okagqp-test-bcregrestricted.apigee.io/docs/docserviceproxy/1/types/documentSummary).

| Document Class | Document Class Description | Schedule Number | Sequence Number |
| -- | -- | -- | -- |
| COOP | Cooperatives | 8001 | 90 |
| SOCIETY | Societies | 8001 | 90 |
| PPR | Personal Property Registry | 1111 | 91 |
| OTHER | Other | 1111 | 91 |
| MHR | Manufactured Homes | 4029 | 91 |
| CORP | Corporations | 0030 | 91 |
| FIRM | Firms | 8004 | 90 |
| NR | Name Requests | 6000 | 66 |

### Notes

- Some document classes have the same schedule and sequence numbers
  - See Cooperatives and Societies
- Not all document classes are represented by this table
  - This table covers the possible document types that may be scanned by the Scanning Application only


### Sequence Number

A 2 digit value, these numbers used to indicate the year that the document was from - this helped quickly identify document boxes that were due to be purged. This practice was halted and now each Schedule Number has a set Sequence number. 

### Schedule Number

A 4 digit value, this determines the type of document, and further how it needs to be stored. These values are never changed. They can be added to if new document types are created. 

## Box Number

A 4 digit value specific to the physical box holding the paper documents. Every newly constructed box for a specific Schedule number uses the last box number + 1. 