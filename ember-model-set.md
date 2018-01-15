- Authentication 에 들어있는 uid키값으로 DB키값만들기<br>
`s=this.session.currentUser.id`<br>
`r.store.createRecord('user',{id: s,name: "sdsd"}).save()`