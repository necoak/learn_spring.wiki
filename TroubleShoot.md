

- `org.apache.ibatis.binding.BindingException: Invalid bound statement`
  - MapperXMLの置き場を mapper namespaceと同じフォルダ階層にしたら解決したが、、
```
org.apache.ibatis.binding.BindingException: Invalid bound statement (not found): uim.domain.repository.todo.TodoRepository.findAll
```
