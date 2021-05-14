# Socket communication thread

## thread1()
**Pathway to receive photos and bounding box from the detection camera**
* parameter: client_socket, address
* return: nothing

## thread2()
**Path to send photos received from detection to notice application**
* parameter: client_socket, address
* return: nothing

## thread3()
**Path to send calculated height to notice application**
* parameter: client_socket, address
* return: nothing

## thread4()
**Pathway to receive coordinates from tracking camera**
* parameter: client_socket, address
* return: nothing

## thread5()
**Path through which the integrated application receives information from the tracking camera**
* parameter: client_socket, address
* return: nothing

## thread6()
**Path to receive photos from tracking camera**
* parameter: client_socket, address
* return: nothing

## thread7()
**Path through which the integrated application receives tracking image from the tracking camera**
* parameter: client_socket, address
* return: nothing

