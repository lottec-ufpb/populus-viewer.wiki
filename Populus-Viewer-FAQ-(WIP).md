## Getting Started

### How can I create an account?

You can either sign in with an existing matrix account, or create a new account. 

To create a new account on the publicly available populus server, got to [the login page](https://opentower.github.io/populus-viewer/), click "register", and then enter your name and a password. You'll be prompted to complete a capcha, and then logged in to populus.

To create an account using an SSO provider (like Google, Facebook, Github, or 0Auth), first find a server that supports that SSO provider (matrix.org is a good choice), and then enter that server's name on the [login page](https://opentower.github.io/populus-viewer/). A list of SSO provider options should appear, and you can click the one that you want to use. 

### How do I sign in and out of Populus?

To sign in, enter your username, password and homeserver on the initial landing page. To log out, navigated to your profile (in the upper right of the resource listing), and click "logout"

[Video Demonstration](https://user-images.githubusercontent.com/6383381/179047864-53962938-1094-40c8-8e60-cd3af4d4ca00.mp4)

### How can I integrate Populus with a university login system?

To do this, you'll need to 

1. Run your own matrix server (probably a [Synapse](https://matrix-org.github.io/synapse/latest/setup/installation.html) instance).

2. fFigure out if your university login supports SAML or OpenId Connect. 

3. Get your university's IT department to help you configure your Synapse server to authenticate with your university using those services.

If you then enter the address for your matrix server when logging in to Populus, you should be able to select from these options for login, in the same way you would select another SSO provider.

General information on configuring OpenId Connect Providers can be found [here](https://matrix-org.github.io/synapse/latest/openid.html). A helpful blog post about configuring Synapse for authentication via SAML can be found [here](https://nickx.hu/posts/2020-07-13-matrix-synapse-shibboleth-saml.html).

## Managing Resources

### How do I upload a PDF or other annotatable resource?

First, click the file upload icon

![20220907_13h59m18s_grim](https://user-images.githubusercontent.com/6383381/188958683-93520ed0-6737-4e59-8691-e1101f5ed08c.png)

Then select a file to discuss, a name for the discussion, and optionally create a short description. If the name you'd like to use isn't available, you can create an "alias" for your discussion under "advanced settings". The alias will distinguish your discussion from other discussions with the same displayed name.

### How do I edit the details of a file I'm discussing?

First, click on the "show more" three dots on the card associated with the discussion:

![populus-ui](https://user-images.githubusercontent.com/6383381/189550939-04274446-52f9-4be9-9047-01941afec3e7.png)

Then click the "gear" icon from the options that appear. This will open the settings for the room, where you can edit the file details and more generally manage the discussion. This is also where you can set an "avatar" image for the resource that will determine what the resource looks like in listings.

### How do I add a file to a collection?

Hover your cursor over the collection name. A "show more" three dots icon will become visible. If you're allowed to manage the discussion, clicking the three dots will reveal icons for all of the actions you're allowed to perform on the collection. The square box icon with a plus means "add a new discussion to this collection".

![add-discussion](https://user-images.githubusercontent.com/6383381/189551282-56ffd3f2-7373-448f-a5b1-743038007c0a.png)

### How do I control who has access to a collection?

You can manage membership for a collection by clicking the icon with an image of a person and a plus sign:

![populus-spaces-controls](https://user-images.githubusercontent.com/6383381/191106052-d056d606-4eae-48c2-86e2-a23e34ecc42a.png)

This will open a menu that lets you invite, remove, and ban people from your collection.

More fine-grained access control settings can be accessed by clicking the "gear" icon that's to the right of the person-plus icon, and adjusting the settings for the collection.

### How do I open a resource in a collection?

If you click on the icon for the resource, a filter will be applied to your list of resources to pull that one resource into view. You can then view it as usual using the instructions under **Viewing Resources**, below.

## Viewing Resources

### How do I view a resource?

Click on either the resource title or the resource's image to navigate to the resource.

![populus-ui](https://user-images.githubusercontent.com/6383381/191336958-ffed0c73-a34e-43f3-b6b1-13ff9d4af44f.png)

### How do I create an annotation?

To create an annotation you need to 1. highlight what you want to annotate and 2. press the annotation button.

The annotation button looks like this:

![populus-bar](https://user-images.githubusercontent.com/6383381/191825755-5df71d1c-5aea-4933-80d9-066a46489933.png)

To create a selection:

1. For text: just highlight the text in the usual way

2. For audio: *long press* in the timeline around where you want to annotate. Resize by dragging the ends of the higlighted region

3. For video: Just like with audio, but if you select a portion of timeline and then click or tap the video itself, a selection rectangle will occur that you can use to annotate just a specific region of the video during that portion of the timeline.

4. For images: *long press* to create a selection rectangle, the resize or move the rectangle to indicate the region you want to annotate.

### How do I view and reply to an existing annotation?

Click on the annotation. The annotation and associated discussion will appear in a sidebar on the right side of your screen (or over the whole screen on a smaller mobile device). While viewing an annotation, you can toggle the visibility of the associated discussion by clicking the "discussion" icon in the vertical bar on the right hand side of the screen:

![populus-sidebar](https://user-images.githubusercontent.com/6383381/191828013-a2080445-514f-4045-9c1e-3ff8b55a489d.png)

### How do I delete an annotation?

While viewing the annotation, press the "delete" button from the document controls at the bottom of the screen, and confirm that you want to delete the annotation.

![populus-bar](https://user-images.githubusercontent.com/6383381/191828882-adf9e541-8552-4257-ab8f-9e3db144e9d8.png)

Populus will generally not allow you to delete other people's annotations, unless you're the owner of the resource being annotated.

### How can I view a list of annotations?

To view a list of annotations, click the annotation listing toggle icon while viewing a resource:

![20220926_14h12m58s_grim](https://user-images.githubusercontent.com/6383381/192361361-4266d2d8-e423-46df-8966-b0856fb9aba3.png)

You can filter the listing using the search bar at the bottom. Pro tip: type "@" to filter by annotation creator, and type "~" to use a special filter like "unread" or "questions"

### How can I control who is allowed to comment on an annotation?

To control access to a particular annotation, first access the settings for that annotation, by clicking the "more options" dots while viewing the annotation:

![20220926_14h21m23s_grim](https://user-images.githubusercontent.com/6383381/192362940-8b88589f-c838-42fe-ab7a-548901e19b27.png)
![20220926_14h21m08s_grim](https://user-images.githubusercontent.com/6383381/192362938-38dee4e4-88c3-4f01-aef0-ffdb7065a48a.png)

You can then use the settings modal to control who is allowed to do what in the annotation. In particular, to make the annotation "read only", change the settings so that not everybody is allowed to send messages in the annotation:

![20220926_14h28m15s_grim](https://user-images.githubusercontent.com/6383381/192363540-67bbedc7-2b9e-4597-b135-3b8b233708fc.png)

### How can I control who has access to an annotation?

Access the settings for the annotation, as above, and then click access to configure who has access. In particular, setting "join rule" to "invite only" will prevent others from joining by clicking the anotation, and setting "visibility" to "hidden" will prevent non-members from seeing the annotation. 

![20220926_14h31m28s_grim](https://user-images.githubusercontent.com/6383381/192364327-c3b9cf43-808f-49e3-922c-b8d0155c9863.png)
