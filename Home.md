---
User story: post
Jira: An Awesome Blog Post
---


= Making a 3scale product public in a private cluster


If you have a private cluster and create a product in 3scale, the resulting product URL is not addressable from the internet by default.

If you want to make a 3scale product API URL addressable from the internet:

. Contact Red Hat support asking for a public router in your cluster.
+
NOTE: This task only needs to be performed once. You can reuse this router for all product URLs you need to expose

. Create a `type=public` label on each route that you want to expose:

.. Navigate to the `redhat-rhmi-3scale` project in the OpenShift console.

.. Select the route you want to expose. Your route has the format:
+
----
https://<product-name>-3scale-apicast-production.apps.<cluster-suffix>
----

.. Select the *YAML* tab.

.. Add the following to the `labels` section:
+
----
newLabel:type=public
----
.. Save your changes.

.. To verify your configuration, test the 3scale product API URL from the public internet.
