Most varieties of written works in Freebase share a common type, [[Written Work|http://www.freebase.com/view/book/written_work]]. This type contains properties that are (potentially) common to any mode of writing. Additional types can be added in order to include properties that are specific to a kind of written work. 

## Properties of the Written Work type

* **Author**: This can be the author, poet, playwright, reviewer, or other type of writer. Only the primary contributors should be listed here; people who have only contributed introductions, or works collected in an anthology, for example, should not be listed. Multi-author works should display the authors in the order in which they are credited in the text; this is especially important for scholarly publications. Note that authors, while most commonly people, can also corporate entities such as companies, organizations, government agencies, and so on.

 * See also the notes under Editor, below.

 * When querying, if no author is found, then to deduce authorship you should query for the /book/written_work/editor.

* **Editor**: The editor of the work; this will usually be used for anthologies, textbooks, and other reference works.

 * If the editor would be listed as the editor for all editions (e.g. the editor of an anthology or collection), they should be entered on the written work type.

 * If the editor is only an editor of one or a few editions (such as a critical or annotated edition), the editor should be entered on the book edition type. See [Entering data for a Book#Book_Editions](Entering_data_for_a_book#wiki-anchor1)

 * Note that authors (which includes editors), like all topics in Freebase, can have only one display name for their topics. Because many authors publish works either under a pseudonym or under a variation of their given name, the name of their topic may be different from the way their name is listed on the work.

 * Note also that if you create a new author via these properties, Freebase will automatically add the type [[Person|http://www.freebase.com/view/people/person]] to the topic. If the author is actually a company, organization, government agency or the like, please edit that topic and remove the type Person from it.

* **Date written**: This should be the date the work was completed, if known. This is especially useful for older texts where the publication dates are not known or relevant and for works that were published substantially after their completion.

* **Copyright date**: The date or dates that this work was copyrighted, if any.

* **Date of first publication**: The first time the work was published in any form, if known.

* **Subjects**: The subjects that this work is about; this can be a highly structured value, such as those used by the Library of Congress, or can be a simpler value.

* **Original language**: The language(s) that the text was first composed in. See [[Entering a Translated Work of Literature|Entering_a_translated_work_of_literature]] for help on entering translations.

* **Online versions**: This provides a link to any online versions of the text. You can access this property in the Weblinks box; when you enter a URL, the menu in the type column will include the option "online versions".

## Translations

See [[Entering a Translated Work of Literature|Entering_a_translated_work_of_literature]] for information about entering translations.

## Other types that can be added to Written Works

The type Written work only contains the most basic information, but this will be sufficient only for a very small number of works. More information than can be stored in just these properties can be found for most types of writing. These are the types currently in the Freebase commons that complement Written work and their properties.

### [[Book|http://www.freebase.com/type/schema/publishing/book]]

See [[Entering Data for a Book|Entering_data_for_a_book]] for more information about using this type.

### [[Short Story|http://www.freebase.com/type/schema/publishing/short_story]]

A short story is any work of prose fiction shorter in length than a novel. There is obviously going to be a fuzzy boundary, so use your best judgment if you're not sure. Note also that short stories can be published as stand-alone books. In these cases, the topic should have both the [[Book|http://www.freebase.com/type/schema/publishing/book]] and [[Short story|http://www.freebase.com/type/schema/publishing/short_story]] types.

* **Characters**: any characters who appear in the story.

* **Part of series**: if the story is part of a series of stories (or stories and books), that can be entered here.

* Genre describes the class of literature the story belongs to, rather than its subject matter.

### [[Poem|http://www.freebase.com/type/schema/publishing/poem]]

Note that, like short stories, poems can be published as stand-alone books. In these cases, the topic should have both the [[Book|http://www.freebase.com/type/schema/publishing/book]] and [[Poem|http://www.freebase.com/type/schema/publishing/poem]] types.

* **Verse Form**: the form of verse used in the poem

* **Meter**: the meter, if any, that the poem uses

### [[Scholarly Article|http://www.freebase.com/type/schema/publishing/scholarly_work]] 

See [[Entering Scholarly Works and Citations|Entering_scholarly_works_and_citations]] for more information about this type.

### [[Review|http://www.freebase.com/type/schema/publishing/review]]

The Review type can be used for a review of any type of media: book, film, video game, etc.

* **Reviewed Work**: the work or works that are reviewed in the article. Since a single review column often covers more than one work, all works reviewed in the column should be listed here, rather than creating a separate review for each.

* Note that Review has an included type of [[Published Work|http://www.freebase.com/type/schema/publishing/published_work]]; this is because a review is almost always contained in a larger publication, such as a magazine or newspaper issue or a book. See [[Entering the Contents of a Book or Periodical|Entering_the_contents_of_a_book_or_periodical]] for information about how to enter information about where the review was published.

* You can also enter the reviews for a specific work (book, film, etc.) from that work’s own topic page by adding the type [[Reviewed Work|http://www.freebase.com/type/schema/publishing/reviewed_work]] to the topic. This will add the property Reviews of this work, which will allow you to enter any reviews by following the steps above.

### [[Short Non-fiction|http://www.freebase.com/type/schema/publishing/short_non_fiction]] 

All types of short non-fiction that don't fall into another category can be entered using the Short non-fiction type. This includes essays, articles, introductions, etc. The difference between these modes of writing is not always clear-cut, and there are probably more different possible types of non-fiction writing than it would make sense to try to model (especially since they all have pretty much the same types of data we can collect).

* Mode of Writing is the type of work the piece is, e.g. an essay, article, introduction, etc.

 * This is an enumerated list, which helps to limit the possible number of choices, and prevents redundant types. If the mode you want does not appear on the list, please post a message in the Publishing commons and someone will be able to add it for you.

* Note that Short non-fiction has an included type of [[Published Work|http://www.freebase.com/type/schema/publishing/published_work]]; this is because works of this kind are almost always contained in a larger publications, such as magazine or newspaper issues or books. See [[Entering the Contents of a Book or Periodical|Entering_the_contents_of_a_book_or_periodical]] for information about how to enter information about where the piece has been published.