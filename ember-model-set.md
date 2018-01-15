- Authentication 에 들어있는 uid키값으로 DB키값만들기<br>
`s=this.session.currentUser.id`<br>
`this.store.createRecord('user',{id: s,name: "sdsd"}).save()`
- Database 에 uid키값으로 저장된 필드의 데이터값 접근하는법<br>
`this.session.currentUser.get("name")`<br>
`this.session.currentUser.set("name","kdkdk")`<br>
`this.session.currentUser.save()`