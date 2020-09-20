### How to use API Core View/Template

To define a View/Template object.

	var UserView = {};
	ViewUser.render = function(Req, pipeData, ctx, extra) {
		// Keep the function parameter same name above, do not change name.
		// Req: is the Request Request.
		// pipe: is the current pipeData.
		// ctx: is the context Object the user pass into the template.
		// extra: is the extra Object the user pass into the template in mode sen multimail.
		`
			Write your HTML View/Template here!
		`;
	}

Other function plz use require() to import, or define new functions.
to use this on request implementation, let use Req.func.getView(id, data), and enable config.imView.