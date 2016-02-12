#Work Bounty

##Description

Work Bounty allows a client to request work from a community of workers by attaching a bounty reward to completion of a piece of work. Users can be both a client and worker at the same time. The types of rewards range from links with exclusive content, badges, gift card codes, and direct pay-out cash or points. Work items can offer multiple rewards as the client sees fit.

The work items are posted in a public or private directory depending on a user’s choice. Private directories are tied to an organization that was previously started and managed by a user, or group of users. Rights to the private directory can be set to allow all users associated with an organization, or a specific subset of users.
Both public and private directories are full-text searchable including the full work description. Work items can contain attachments that relate to the item. Work items can expire and be automatically pulled from the directory at a given date and time.

A worker has full access to their reward history as well as perpetual access to electronic rewards such as gift card codes, badges, or point and cash totals.

##Technical Summary

The overall platform behind the site is a full RESTful Web API service that the site itself also uses to handle requests coming from the UI. If it can be done in the UI, then an authorized user of the service should be able to perform the same work directly thru requests to the service. Great attention is paid to usability and popular adoption of the API as easy integration with this platform will be one of the most important features for the future of the product and partners.

The data store is MongoDB with redis caches used as needed.

The site itself is a MVC 5 web application that uses jQuery ajax and controller interaction to interact with the backend services. The UI employs bootstrap for an easy, clean and well established responsive UI experience.

Browser compatibility is enforced for IE 11 as well as Safari, Chrome, and Firefox latest versions.




