## 1. Vote 
# url:
localhost:3000/vote_results

### method:
POST

### parameters:
<pre>
uid: Vote uid (unique id for one voting topic)
token: Vote token (one token for each person)
option_uid: Vote option uid (it can be linked to an option for a voting topic in database, like: agree or disagree)
</pre>

### successful response:
Http status: 200
<pre>
{
    "message": "vote successfully"
}
</pre>

### failed response: 
Http status: 404
<pre>
{
    "message": "invalid vote"
}
</pre>

Http status: 400
<pre>
{
    "message": "invalid token"
}
</pre>

Http status: 400
<pre>
{
    "message": "invalid option"
}
</pre>

Http status: 400
<pre>
{
    "message": "already voted before"
}
</pre>


### Note:
<pre>
1. Vote uid should be matched in Database, otherwise would get "invalid vote"
2. Vote token should be matched in Database, otherwise would get "invalid token"
3. Vote option uid should be matched in Database, otherwise would get "invalid option"
4. Vote token only can be used once, otherwise would get "already voted before"
</pre>