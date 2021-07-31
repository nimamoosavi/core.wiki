### this interface used for consume data from kafka and implement in kafka project
you must config the kafka project and add  the project to your microservice and used this interface

# Structure
![kafka-Diagram](/images/kafka.png "kafka Diagram")

### methode
List<Object> kafkaMessages()
> return list of Objects that consume list of Data

BaseDTO<Boolean> removeAll()
> return the result of remove the list of consume objects

Object getLastMessage();
>return the last of object that consumed in list

< R > R getLastMessage(Class<R> tClass)
>tClass the object of class you want cast to it
>
> < R >    the type of class you want return
>
> return the last of object that consumed in list

Object getFirstMessage();
> return the first of object that consumed in list

< R > R getFirstMessage(Class<R> tClass)
>tClass the object of class you want cast to it
>
> < R >    the type of class you want return
>
> the first of object that consumed in list

Object getAndRemoveFirstMessage();
>return the first of object that consumed in list
>
> remove the object from list after return

< R > R getAndRemoveFirstMessage(Class<R> tClass)
>tClass the object of class you want cast to it
>
> < R >    the type of class you want return
>
> the first of object that consumed in list
>
> remove the object from list after return

Object getAndRemoveLastMessage();
>return the last of object that consumed in list
>
> remove the object from list after return

< R > R getAndRemoveLastMessage(Class<R> tClass);
>tClass the object of class you want cast to it
>
> < R >    the type of class you want return
>
> return the last of object that consumed in list
>
> remove the object from list after return

int messagesList();
>return the size of consumed Data

Object getMessage(int index);
>index of list you want to get
>
> return the object that consumed in list

< R > R getMessage(int index, Class<R> tClass);
>index  of list you want to get
>
> tClass the object of class you want cast to it
>
> < R >    the type of class you want return
>
> return the object that consumed in list

< R > R getAndRemoveMessage(int index, Class<R> tClass);
> index  of list you want to get
>
> tClass the object of class you want cast to it
>
> < R >    the type of class you want return
>
> return the object that consumed in list
>
> remove the object from list after return