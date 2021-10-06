# without sessionUser
    ## route = '/'- splash page  

    ## route = '/login' method=['GET', 'POST'] - log-in  
        updates sessionUser

    ## route = '/signup' method=['GET', 'POST'] - sign-up
        updates sessionUser

# with sessionUser
    ## route = '/'- portfolio
       ### BP = '/users/'
            endpoint = '/<int:id>/buying-power' methods=["PUT"]
                updates sessionUser

            endpoint = '/<int:id>/assets' methods=["GET", "POST", "PUT"]
                updates user_assets

            endpoint = '/<int:id>/lists' methods=["GET", "POST", "PUT"]
                updates user_lists

        ### BP = '/stocks'
            endpoint = '/'
                updates all_stocks
            