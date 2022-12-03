## Services

This is the entity(i.e. Google, Spotify, etc) that is associated with a set of documents (terms of service, privacy policies, etc), and Points(see below) the service. Data about services is [available via a rest api](https://developers.tosdr.org/dev/GET-%2Fservice%2Fv1%2F.215449612.html)

this API is how we get almost all of the relevant data for building the dataset

## Documents

terms of service, privacy policies, etc associated with a Service and a set of points. it is identified by a numeric `document_id`

## Points

We refer to these within the code as annotations, though they are referred to as points in the json data associated with a service. This is how the score for each service is calculated. Most points have an associated quote that is a slice of a specific section of a document, and is has a `case_id` that links it to a specific Case(see below)

## Cases

each quote from a document(associated with a Service) is associated with a case, which has a title and numeric ID. Each case is also associated with a specific topic(which clusters cases together under concepts like "Ownership"). While cases does have it's own dedicated API, we actually get the data for the cases from the services_api

