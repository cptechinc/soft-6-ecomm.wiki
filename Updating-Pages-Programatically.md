One of the things I found looking at dplus is that we need familyid on the family-page template
We could use $page->name to cover this but sometimes in Dplus you'll want that to be a little more descriptive that needed in the ecomm. For example The family for **red paint** has the name red. In dplus we would recommend using something like _red-paint_ but for page name the url would look like 
**/store/products/paints-stains/paints/_red-paint_/** it's a little subtle thing but I think the user might want a cleaner url and maybe a little more descriptive than the familyid that dplus uses. 

For now we are going to set some familyids using the name and the category they're in.

So for all family pages that are under the category paints we will change the familyid to resemble
{paint-color}-paint

Processwire will let you to this programmatically

`$paints = $pages->get('/products/paints-stains/paints')->children('template=family-page');`

Then you can go through them 

```
foreach ($paints as $paint) {
  $paint->of(false);
  $paint->familyid = "$paint->name-paints";
  $paint->save();
}
```

