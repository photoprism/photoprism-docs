# Labels #

!!! tldr ""
    Looking for more accurate AI labels? Try our [Ollama](../ai/using-ollama.md) or [OpenAI](../ai/using-openai.md) integration or configure a [custom ONNX model](../../developer-guide/vision/label-models.md#custom-models).

PhotoPrism uses labels to classify images.
Other tools use the term tags instead of labels.
Labels are set automatically when adding new photos.
You can manually add new labels or edit/remove the ones that have been created by us.
Under [*Settings > Content*](../settings/library.md#labels), you can choose whether labels are also assigned based on the title, caption, subject, and keywords of a picture.

In *Labels* you find all labels of your photos and videos.
You can star labels by clicking :material-star:. Starred labels will be listed first.

PhotoPrism also attaches each generated label to a broader group (or category) of labels. For example, there is a general category 'vehicle' which will include labels such as 'cab', 'catamaran', 'lifeboat' and 'bullet train'. These broad label categories cannot be edited, but can be used in a search, in an identical way to all other labels.

You may wish to see these broad label categories in addition to the usual labels in the *Labels* pages. Clicking the icon in the upper right-hand corner will switch between turning them on :material-eye: ('Show More') and off :material-eye-off: ('Show Less'). You can also include these label categories as part of a more complex search filter - the label categories from your photos will appear in the search filter bar as a drop-down selection under the option 'All Categories'.

![Screenshot](img/labels-1-2503.jpg){ class="shadow" }

### View all Photos with a Label ###
1. Go to *Labels*
2. Click on the label you are interested in

    ![Screenshot](img/labels-2-2503.jpg){ class="shadow" }
    ![Screenshot](img/labels-3-2503.jpg){ class="shadow" }

!!! info ""
    Alternatively you can use the search field in Photos/Videos. You search for photos with a special label like this: `label:dog`.

### Add Labels to Photos ###

1. Go to the photo [*edit dialog*](edit.md)
2. Go to *Labels* tab
3. Click on the *label field* in the last row of the label table
4. Enter a label name
5. Click :material-plus: on the right side of this row

    ![Screenshot](img/add-label-2503.jpg){ class="shadow" }

### Remove/Delete Labels from Photos ###

Labels that have been set automatically can be removed.
Manually added labels can be deleted.

1. Go to the photo [*edit dialog*](edit.md)
2. Go to *Labels* tab
3. Click the :material-minus:/:material-delete: button of the label you want to remove/delete

    ![Screenshot](img/remove-label-1-2503.jpg){ class="shadow" }

!!! info ""
    Removed labels have a confidence of 0% and can be activated again at any time by clicking *add*.

   ![Screenshot](img/remove-label-2-2503.jpg){ class="shadow" }

!!! info ""
    You can hide Labels in [Settings](../settings/general.md)

### Rename Labels ###

1. Go to *Labels*
2. Click on the label name you want to rename
    ![Screenshot](img/edit-label-1-2503.jpg){ class="shadow" }
3. Change the name
    ![Screenshot](img/edit-label-2-2503.jpg){ class="shadow" }
4. Click save

!!! danger ""
    Be aware this change applies to all photos that have this label.

### Delete Labels ###
You can permanently delete a label. No file will get a deleted label set during indexing.

1. Go to *Labels*
2. Select the label you want to delete
3. Open the context menu
4. Click :material-delete:

    ![Screenshot](img/delete-label-1-2503.jpg){ class="shadow" }

5. Confirm

    ![Screenshot](img/delete-label-2-2503.jpg){ class="shadow" }

!!! danger ""
    In case you want a deleted label to appear again, you need to add it to one photo and then index all files again.
