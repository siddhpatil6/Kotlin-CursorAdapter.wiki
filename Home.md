`override fun bindView(view: View?, p1: Context?, cursor: Cursor?){`

        var tvName=view?.findViewById<TextView>(R.id.tvName)
        var text=cursorz?.getColumnIndex(cursor?.getColumnName(1)!!)
        Log.d("kk-->>",text.toString())
        tvName?.text=cursor?.getString(cursor?.getColumnIndexOrThrow("NAME")!!)
`}`


`override fun newView(p0: Context?, p1: Cursor?, parent: ViewGroup?): View`
`{`

      return LayoutInflater.from(contextz).inflate(R.layout.cursor_row, parent, false);

`}`

`public Cursor swapCursor(Cursor newCursor)`<br>
`{`
        `if (newCursor == mCursor) { `<br>
            `return null;`<br>
        `}`<br>
        `Cursor oldCursor = mCursor;`<br>
        `if (oldCursor != null) {`<br>
            `if (mChangeObserver != null) oldCursor.unregisterContentObserver(mChangeObserver);`<br>
            `if (mDataSetObserver != null) oldCursor.unregisterDataSetObserver(mDataSetObserver);`<br>
        `}`<br>
        `mCursor = newCursor;`<br>
        `if (newCursor != null) 
{`<br>
            `if (mChangeObserver != null) newCursor.registerContentObserver(mChangeObserver);`<br>
            `if (mDataSetObserver != null) newCursor.registerDataSetObserver(mDataSetObserver);`<br>
            `mRowIDColumn = newCursor.getColumnIndexOrThrow("_id");`<br>
            `mDataValid = true;`<br>
            `// notify the observers about the new cursor`<br>
            `notifyDataSetChanged();`<br>
        `} else {`<br>
            `mRowIDColumn = -1;`<br>
            `mDataValid = false;`<br>
            `// notify the observers about the lack of a data set`<br>
            `notifyDataSetInvalidated();`<br>
        `}`<br>
        `return oldCursor;`<br>
`}`<br>