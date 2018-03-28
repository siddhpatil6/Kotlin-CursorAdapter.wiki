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