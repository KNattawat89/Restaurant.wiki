\#Using for Book's module.

\*\*this path goes under /book/\*\*\*\*\*

\### add type of books

create the type of book

\#### URL

\`POST /type\`

\#### REQUEST BODY

REQUEST BODY

| Parameter | Type | Description |

|----------|:-------------:|------:|

| name | string | name of book's type |

EXAMPLE

\`\`\`

{

name: "COMPUTER"

}

\`\`\`

\#### success

RESPONSE

| Parameter | Type | Description |

|----------|:-------------:|------:|

| type | string | book's type |

EXAMPLE

\`\`\`

{

type : "Computer"

}

\`\`\`

\#### fail

\`500 \` ( Create type failed )

\*\*\*

