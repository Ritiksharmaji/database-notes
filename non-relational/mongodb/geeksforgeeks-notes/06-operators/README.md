# MongoDB Operators

GeeksforGeeks MongoDB tutorial — section 06. Notes are in my own words.

An **operator** in MongoDB is a special key that starts with a **`$`** sign, like `$gt`, `$inc` or `$concat`. It tells MongoDB to *do something* instead of matching a plain value.

This section covers seven groups of operators:

1. **Comparison** operators: `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$cmp`
2. **Logical** operators: `$and`, `$or`, `$not`, `$nor`
3. **Arithmetic** operators: `$add`, `$subtract`, `$multiply`, `$divide`, `$abs`, `$floor`
4. **Field update** operators: `$currentDate`, `$inc`, `$max`, `$min`, `$mul`, `$rename`, `$setOnInsert`
5. **Array expression** operators: `$isArray`, `$size`, `$arrayElemAt`, `$concatArrays`, `$reverseArray`
6. **Array update** operators: `$push` (with `$each`, `$position`, `$sort`, `$slice`), `$pop`, `$pull`, `$pullAll`, `$`, `$[]`
7. **String expression** operators: `$concat`, `$strcasecmp`, `$toUpper`, `$toLower`, `$substrCP`

## Topics

- [x] The three kinds of operators (read this first) → [`01-the-three-kinds-of-operators.md`](01-the-three-kinds-of-operators.md)
- [x] Comparison query operators (overview) → [`02-comparison-query-operators.md`](02-comparison-query-operators.md)
- [x] $eq (equal to) → [`03-eq.md`](03-eq.md)
- [x] $ne (not equal) (my addition) → [`04-ne.md`](04-ne.md)
- [x] $gt (greater than) → [`05-gt.md`](05-gt.md)
- [x] $gte (greater than or equal) (my addition) → [`06-gte.md`](06-gte.md)
- [x] $lt (less than) → [`07-lt.md`](07-lt.md)
- [x] $lte (less than or equal) (my addition) → [`08-lte.md`](08-lte.md)
- [x] $in and $nin (my addition) → [`09-in-and-nin.md`](09-in-and-nin.md)
- [x] $exists and $type (my addition) → [`10-exists-and-type.md`](10-exists-and-type.md)
- [x] $regex (my addition) → [`11-regex.md`](11-regex.md)
- [x] $cmp (compare two values) → [`12-cmp.md`](12-cmp.md)
- [x] Logical query operators (overview) → [`13-logical-query-operators.md`](13-logical-query-operators.md)
- [x] $and (AND operator) → [`14-and.md`](14-and.md)
- [x] $or (OR operator) → [`15-or.md`](15-or.md)
- [x] $not (NOT operator) → [`16-not.md`](16-not.md)
- [x] $nor (NOR operator) → [`17-nor.md`](17-nor.md)
- [x] $add → [`18-add.md`](18-add.md)
- [x] $subtract → [`19-subtract.md`](19-subtract.md)
- [x] $multiply → [`20-multiply.md`](20-multiply.md)
- [x] $divide → [`21-divide.md`](21-divide.md)
- [x] $abs → [`22-abs.md`](22-abs.md)
- [x] $floor → [`23-floor.md`](23-floor.md)
- [x] Field update operators (overview) → [`24-field-update-operators.md`](24-field-update-operators.md)
- [x] $currentDate (detail) → [`25-currentdate.md`](25-currentdate.md)
- [x] $setOnInsert (detail) → [`26-setoninsert.md`](26-setoninsert.md)
- [x] $max (update operator) → [`27-max.md`](27-max.md)
- [x] $min (update operator) → [`28-min.md`](28-min.md)
- [x] $inc (increment) → [`29-inc.md`](29-inc.md)
- [x] $mul (multiply a stored field) → [`30-mul.md`](30-mul.md)
- [x] $rename → [`31-rename.md`](31-rename.md)
- [x] $set and $unset (my addition) → [`32-set-and-unset.md`](32-set-and-unset.md)
- [x] $isArray → [`33-isarray.md`](33-isarray.md)
- [x] $size (array length expression) → [`34-size.md`](34-size.md)
- [x] $arrayElemAt → [`35-arrayelemat.md`](35-arrayelemat.md)
- [x] $concatArrays → [`36-concatarrays.md`](36-concatarrays.md)
- [x] $reverseArray → [`37-reversearray.md`](37-reversearray.md)
- [x] $elemMatch (my addition) → [`38-elemmatch.md`](38-elemmatch.md)
- [x] $all (my addition) → [`39-all.md`](39-all.md)
- [x] $push → [`40-push.md`](40-push.md)
- [x] $addToSet (my addition) → [`41-addtoset.md`](41-addtoset.md)
- [x] $pop → [`42-pop.md`](42-pop.md)
- [x] $pull → [`43-pull.md`](43-pull.md)
- [x] $pullAll → [`44-pullall.md`](44-pullall.md)
- [x] Positional operator $ → [`45-positional-operator.md`](45-positional-operator.md)
- [x] All positional operator $[] → [`46-all-positional-operator.md`](46-all-positional-operator.md)
- [x] Filtered positional $[<identifier>] with arrayFilters (my addition) → [`47-filtered-positional-identifier-with-arrayfilters.md`](47-filtered-positional-identifier-with-arrayfilters.md)
- [x] $concat → [`48-concat.md`](48-concat.md)
- [x] $strcasecmp → [`49-strcasecmp.md`](49-strcasecmp.md)
- [x] $toUpper → [`50-toupper.md`](50-toupper.md)
- [x] $toLower → [`51-tolower.md`](51-tolower.md)
- [x] $substrCP → [`52-substrcp.md`](52-substrcp.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
