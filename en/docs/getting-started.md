# Quick Start

Using CDN Pro to accelerate and distribute your content involves the following steps:

1. [Log in](</docs/portal/accessing-portal/logging-in.md>) to the portal.
2. [Create a property](</docs/portal/edge-configurations/managing-properties.md>), which is the configuration to be deployed to the proxy server(s).
3. [Edit the property](</docs/portal/edge-configurations/editing-properties.md>) if necessary.
4. [Validate the property](</docs/portal/tasks/validations.md>).
5. Optionally [deploy the property to staging servers](</docs/portal/edge-configurations/deploying-property.md>) and make sure the cache behaves as expected.
6. [Deploy the property to production servers](</docs/portal/edge-configurations/deploying-property.md>) and make sure the cache behaves as expected. If you began your free trial of CDN Pro, you must submit at least 5 requests to content deployed to the staging environment before you can deploy to production.
7. [Create an edge hostname](</docs/portal/traffic-management/creating-edge-hostname.md>) for the service hostname(s) in the property.
8. Modify your DNS to add a CNAME record to point your service hostname(s) to the edge hostname.

The following figure shows the steps to follow when using CDN Pro to accelerate your content.

![null](</docs/resources/images/getting-started-flowchart.png>)

To configure CDN Pro programmatically, you can also use the [API](</apidocs>) or the [CDN Pro CLI](https://github.com/mileweb/CDNPro-CLI).

To help you get started, check out the [Getting Started with CDN Pro Video](<https://www.{{siteDomain}}/wp-content/uploads/videos/cdnpro_v1.mp4>).
