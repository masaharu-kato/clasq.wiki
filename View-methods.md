# SELECT methods

## Choose a table  
_table_: **Table** = _db_.**table**(_table_name_: **str**)  
_table_: **Table** = _db_[_tablename_: **str**]  
  
_db_: **Database**  

e.g. `books = db.table('books')`

## Choose a column  
_column_: **Column** = _view_.**column**(_column_name_: **str**)  
_column_: **Column** = _view_.**col**(_column_name_: **str**)  
_column_: **Column** = _view_[_column_name_: **str**]  

_view_ : **View**  
**_Note_**: **Table** and **Column** is a subclass of **View**.  
  
e.g.1 `book_name = books.column('name')`  
  
## Join tables
### INNER join
_view_: **View** = _base_view_.**inner_join**(_factor_view_: **View**, _condition_: **Term**)  
_view_: **View** = _base_view_.**inner_join**(_factor_view_: **View**, _factor_table_column_name_=_base_table_column_name_: **str**)  
  
_base_view_: **View**
  
e.g.1a `book_sales = db['books'].inner_join(db['sales'], db['sales']['book_id'] == db['books']['id'])`  
e.g.1b `book_sales = db['books'].inner_join(db['sales'], book_id='id')`  
e.g.2 `book_sales = db['sales'].inner_join(db['books'], id='book_id')`  
  
### Other join types
_view_ = _base_view_.*left_join*(...)  
_view_ = _base_view_.*right_join*(...)  
_view_ = _base_view_.*outer_join*(...)  
  
## WHERE 
_view_: **View** = _base_view_.**where**(term: **Term**)  
_view_: **View** = _base_view_[term: **Term**]  
_view_: **View** = _base_view_.**where**(_column_name_=_value_: **Any**)  
  
_base_view_: **View**  
  
e.g.1 `expensive_books = db['books'].where(db['books']['price'] >= 1000)`  
e.g.2a `published_books = db['books'].where(db['books']['published'] == True)`  
e.g.2b `published_books = db['books'].where(published=True)`  
e.g.3 `recent_book_sales = book_sales.where(book_sales['date'] >= '2022-01-01')`  

## ORDER BY
_view_: **View** = _base_view_.**order_by**(*_ordered_columns_: **OrderedColumn**)  
_view_: **View** = _base_view_.**order_by**(_column_name_=order: **bool** | **Order**, ...)  
  
_base_view_: **View**  
_ordered_columns_: _column_ (**Column**) or **+**_column_ represents ASC, **-**_column_ represents DESC.  
_order_: **True** or **Order.ASC** represents ASC, **False** or **Order.DESC** represents DESC.  
  
e.g.1a `ordered_books = db['books'].order_by(db['books']['name'], -db['books']['published_date'])`  
e.g.1b `ordered_books = db['books'].order_by(name=True, published_date=False)`  
e.g.1c `ordered_books = db['books'].order_by(name=Order.ASC, published_date=Order.DESC)`  
  
## Columns
_view_: **View** = _base_view_.**columns**(*_columns_: **Column**, _extra_column_name_=_term_: **Term**, ...)  
_view_: **View** = _base_view_.**columns**(_column_name_=_select_or_not_: **bool**, ... , _extra_column_name_=_term_: **Term**, ...)  
_view_: **View** = _base_view_.**cols**(...)  
_view_: **View** = _base_view_[...]  
  
_base_view_: **View**  
_columns_: Columns to select  
  
e.g.1a `view = db['books'].columns(db['books']['id'], db['books']['name'])`  
e.g.1b `view = db['books'].columns(id=True, name=True)`  

## Single result
_single_view_: **SingleView** = _base_view_.**single**()  
_single_view_: **SingleView** = _base_view_.**one**()  
  
_base_view_: **View**  
  
e.g.1 `book = db['books'].single()`  

## Limit, Offset
_view_: **View** = _base_view_.limit(_limit_: **int**)  
_view_: **View** = _base_view_.offset(_offset_: **int**)  
_view_: **View** = _base_view_[_offset_:_limit_]  
  
_base_view_: **View**  
    
## Pagenation
_view_pages_: **Iterator[ViewPage]** = _base_view_.pagenate(_n_on_a_page_: **int**)  
_view_pages_: **Iterator[ViewPage]** = _base_view_[_offset_:_limit_:_n_on_a_page_]
  
_base_view_: **View**  
  
