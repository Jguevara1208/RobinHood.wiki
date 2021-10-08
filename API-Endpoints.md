# without sessionUser
  - route = '/'- splash page  
  - route = '/login' method=['GET', 'POST'] - log-in  
    - updates sessionUser
  - route = '/signup' method=['GET', 'POST'] - sign-up
    - updates sessionUser

# with sessionUser
  - route = '/'- portfolio

    - BP = '/users/'
      - endpoint = '/<int:id>/buying-power' methods=["PATCH"]
        - updates sessionUser

      - endpoint = '/<int:id>/assets' methods=["GET", "POST", "PATCH"]
        - updates user_assets

      - endpoint = '/<int:id>/lists/<int:list_id>' methods=["POST", "PATCH", "DELETE"]
      - endpoint = '/<int:id>/lists' methods=["GET", "POST", "DELETE"]
        - updates user_lists

   - BP = '/stocks'
     - endpoint = '/'
       - updates all_stocks
            