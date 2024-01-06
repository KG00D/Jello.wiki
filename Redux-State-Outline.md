## Redux State Outline

### Session
```
session: { 
          user: {
                 email
                 first_name
                 id
                 last_name
                 username
                }
          }
```

### Boards
```
boards: {
         publicBoards: {
                        id: {
                             background_image
                             created_at
                             id
                             is_public
                             name
                             updated_at
                             user_id
                            }
                       }
         myBoards: {
                    id: {
                         background_image
                         created_at
                         id
                         is_public
                         name
                         updated_at
                         user_id
                        }
                   }
         boardDetails: {
                        id: {
                             background_image
                             created_at
                             id
                             is_public
                             name
                             updated_at
                             user_id
                             Lists: {
                                     idx: {
                                           board_id
                                           created_at
                                           id
                                           title
                                           updated_at
                                           Cards: {
                                                   idx: {
                                                         created_at
                                                         description
                                                         id
                                                         list_id
                                                         name
                                                         updated_at
                                                        }
                                                  }
                                          }
                                    }
                            }
                       }
        }
```

### Cards
```
cards: {
        Card: {
               created_at
               description
               id
               list_id
               name
               updated_at
               boardId
               listId
              }
       }
```

### Comments
```
comments: {
           id: {
                card_id
                comment_text
                created_at
                id
                updated_at
                user_id
                commenter_details: {
                                    first_name
                                    last_name
                                    username
                                   }
               }
          }
```