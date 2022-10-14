# Component or Validation link doesn't work after updating the type name

There is a known issue which happens when changing the type name of a element type, for example changing "Components" to "Tools".

This problem is expected to be solved on an next version of this plugin, but for now there is a well known workaround to overcome this issue.

## Reproducing the problem

* Change the Component singular and plural name to "Tool" and "Tools" respectively.
* Click save and wait.

![Change component to tool](images/known_issues/image1_2.png)

* Try to open a "Tool"

![Open a tool](images/known_issues/image2_2.png)
![Open a tool](images/known_issues/image3.png)

* The page will fail opening giving an 404 error.

![Error](images/known_issues/image4.png)

## Workaround

The workaround available is to refresh the permalinks on the WordPress, by following these steps.

* Go to Settings -> Permalinks

![Open Permalinks](images/known_issues/image5.png)

* Scroll down and click "Save Changes"

![Permalinks page](images/known_issues/image6.png)

* Trying to open the previous "Tool" again should work now.

![Opening tool](images/known_issues/image7.png)
![Opening tool](images/known_issues/image8.png)
![Opening tool](images/known_issues/image9.png)

# Tag and website info of the element is not appearing after the 1.2.0 update

This happens because the render of the element is generated during the subscription.

## Workaround

* Delete the subscription and resubscribe using the same token on the "IoT Catalogue" setting page.
