// Nhấn tổ hợp phím Ctrl + Shift + I (F12), chọn tab Console
// Với điện thoại hãy sử dụng Kiwi Browser, chọn "Công cụ nhà phát triển"
// Nếu không thể paste script vào, vui lòng nhập 'allow pasteing'

 function removeAllEventListeners(target, eventTypes) {

    try {

        eventTypes.forEach(eventType => {

            const listeners = getEventListeners(target)[eventType];

            if (listeners) {

                listeners.forEach(listener => {

                    target.removeEventListener(eventType, listener.listener);

                });

            }

        });

        console.log("Sucessful! Azota event tracker has been removed");

    } catch (error) {

        console.error("An error occurred: Could not remove event listeners. Error details:", error);

    }

}

const eventTypes = [

    'beforeunload', 'blur', 'click', 'DOMContentLoaded', 'hashchange',

    'keydown', 'load', 'locationchange', 'message', 'mousedown',

    'orientationchange', 'popstate', 'resize', 'scroll', 'touchstart',

    'visibilitychange'

];

removeAllEventListeners(window, eventTypes);

removeAllEventListeners(document, eventTypes);
